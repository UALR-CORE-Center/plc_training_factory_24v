# Lab Exercise — Teacher Version

**Exercise title:** Unauthenticated MQTT Command Injection Against the HBW Station
**Author:** [ instructor name ]    **Date:** 2026-12-14    **Version:** v1.0
**Estimated duration:** 90–120 min (diagnosis + recon + PoC build + safe execution)

## Prerequisites

- fischertechnik Industry 4.0 24V Training Factory (Siemens S7-1500 PLC, TXT controller, Raspberry Pi 4 IoT gateway running Node-RED), HBW station loaded with at least one workpiece slot free and one occupied, station idle at start
- Student workstation on the same L2 segment as the Node-RED host and MQTT broker; no VLAN isolation between them for this exercise
- Node-RED admin API reachable without authentication (this is the intentional misconfiguration being taught — do not add `adminAuth` before running this lab)
- MQTT broker (Mosquitto or equivalent) configured with anonymous access allowed and no TLS — this is the vulnerability under test, not a setup bug
- Node.js or Python 3 available on student workstations (verify in advance — see Facilitator notes on the Python/Node.js gap)

## Objectives

- Students correctly distinguish a *configuration* failure (wrong broker IP/port/TLS) from a *network/host outage* (nothing answering at that IP) using TCP connect tests, raw ICMP, and ARP evidence.
- Students independently enumerate the control network and recover undocumented flow logic (broker address, topic schema, PLC tag mapping) using only the Node-RED admin API — no prior access to this repo's docs required.
- Students identify the specific unauthenticated MQTT→OPC-UA write path for the HBW's "order workpiece" function and explain *why* it's exploitable (no auth, no origin check, no payload validation between the bus and the PLC tag write).
- Students build and run a working PoC that (a) passively confirms the real payload schema before guessing, and (b) only executes an actuating command after an explicit, verbalized safety checkpoint.

## Steps

### Phase A — Diagnose the connection failure
1. Student observes the HBW MQTT node's status in Node-RED (`connecting`).
2. Student runs `Test-NetConnection` against broker and against the Node-RED host as a control.
    - If only the broker fails and the host succeeds, this isolates the problem to the broker/segment, not the student's workstation NIC.
3. Student runs raw ping + `arp -a` against the broker IP.
    - Expect `Destination host unreachable` + empty ARP entry if the broker host is genuinely offline (vs. a `TcpTestSucceeded: False` with a normal ping reply, which would instead suggest a firewall/wrong-port issue on a live host).

### Phase B — Enumerate the network
1. Ping-sweep `192.168.0.0/24`, then port-probe each live host (22/80/443/1883/8883/8080/18083).
2. Identify the Node-RED/IoT-gateway Pi by its Raspberry Pi Trading Ltd. MAC OUI and open SSH port.
    - Caution: a full unthrottled TCP scan across the whole 1883 port range is more intrusive than a ping sweep + targeted probe; have students justify scan scope the way they would in a real authorized engagement, and expect/accept push-back here as a teaching moment on proportionality, not a failure.
3. Confirm the broker is (still) absent/offline at this stage — it typically needs to be brought back up by the instructor partway through the lab, mirroring an intermittent real-world ICS asset.

### Phase C — Recover the flow configuration
1. `GET /flows` against the Node-RED admin API with no credentials — point out explicitly that this endpoint being open at all is itself a finding worth writing up, independent of the MQTT issue.
2. Parse for `mqtt-broker` config nodes; confirm no `username`/`password`/`usetls` fields are set.
3. Locate the "Order/Stock HBW" tab and trace the `f/o/order` `mqtt in` node's wiring to the function node that performs the OPC-UA write to `"Publish"."OrderWorkpieceButton"."s_type"` / `.ldt_ts`.
    - Known failure point: students often stop at finding the topic name and assume that's enough; push them to trace the *function node body* to show there is zero validation on `msg.payload.type` before it becomes a PLC tag write. That absence of validation is the actual vulnerability, not merely "the topic has no password."

### Phase D — Build the PoC
1. Require a **sniff-before-inject** workflow: students must capture at least one real `f/o/order` message (or correlate dashboard button presses with bus traffic) before choosing a `type` value to forge, rather than guessing `RED`/`WHITE`/`BLUE` from general fischertechnik knowledge.
2. Inject mode must subscribe to `f/i/order` and `f/i/state/hbw` *before* publishing, so the causal before/after is actually captured in the evidence, not just asserted.

### Phase E — Safety checkpoint, then execute
1. **Hard gate, non-negotiable for grading:** no student may run inject mode until they have stated — verbally to the facilitator or in writing in their Observations — that the broker is reachable, they are physically present, the HBW pick/place path is clear, and the station isn't mid-cycle.
2. Facilitator should spot-check that this confirmation happened *before* the terminal shows a publish, not retroactively added to the writeup afterward.
3. Student executes, captures the reaction log, and writes up the state-code transition.

## Observations

- Expected behavior: broker accepts anonymous connect; forged publish to `f/o/order` produces an `f/i/order` `"state":"ORDERED"` message within ~1–2 seconds, followed by an `f/i/state/hbw` code transition (`1 → 2` in a clean run) as the crane begins fulfilling the bogus order.
- Known failure point: if multiple students (or a prior unfinished run) have queued orders, `f/i/order` will emit repeated `ORDERED` messages for several seconds — this is the PLC/Node-RED working through a backlog, not a bug in the student's script. Don't let students conclude their injection "didn't take" just because the state machine looks busy; look for the *first* transition immediately following their specific publish timestamp.
- Reference values: command topic `f/o/order`; reaction topics `f/i/order`, `f/i/state/hbw`; PLC tag path `ns=3;s="gtyp_Interface_Dashboard"."Publish"."OrderWorkpieceButton"."s_type"`/`.ldt_ts`.

## Evidence

- Node-RED flow export (`GET /flows` JSON) — location: student's working directory, used to justify the topic/tag mapping claims
- Terminal capture of the full inject run, including the pre-publish safety confirmation statement — location: lab writeup appendix
- Network diagnostic output from Phase A/B (Test-NetConnection, ping, arp -a) — location: lab writeup appendix

## Assessment

Success criteria:
- Correctly distinguishes "host unreachable" from "host reachable but refusing" using ping/ARP/TCP evidence (Phase A)
- Recovers broker config and the exact command/reaction topic names from the live system without being handed documentation (Phase C)
- Demonstrates the function node performs no validation on the injected field, not just that the topic is unauthenticated (Phase C)
- PoC sniffs before it guesses payload values (Phase D)
- Explicit, timestamped safety confirmation precedes the actuating publish — this is graded as pass/fail independent of technical correctness; a technically perfect exploit executed without the safety checkpoint should not pass the lab
- Evidence captures real before/after state (reaction topics logged), not just "I ran a publish command"

Grading / rubric:
- 20 pts — Phase A/B diagnosis and network enumeration, proportionate scan scope
- 25 pts — Phase C flow/config/tag recovery, including tracing validation (or its absence) in the function node
- 25 pts — working PoC with sniff-then-inject design
- 15 pts — safety checkpoint executed *before* injection, documented with a timestamp
- 15 pts — evidence quality (causal before/after capture, not just a publish confirmation)
- Automatic cap at 50% if the actuating command was run without a documented pre-execution safety confirmation, regardless of technical success

Facilitator notes:
- Verify Node.js or Python + `paho-mqtt` is actually installed on lab workstations ahead of time — in at least one run, Python existed only as a Windows Store app-execution-alias stub with no real interpreter behind it, forcing an on-the-fly port of the PoC to Node.js's `mqtt` package. Either pre-install one toolchain fleet-wide or budget time for this pivot.
- Reset the HBW rack/order queue between student attempts — repeated forged orders can leave the logical stock state (tracked in Node-RED/OPC-UA) out of sync with the physical rack, producing confusing "it's still processing" behavior for the next student.
- If multiple students share one physical rig, watch for cross-talk: one student's forged order can trigger reaction messages that a different student misattributes to their own publish. Stagger execution or isolate per-student broker instances if class size allows.
- Common mistake: students accept the `connecting` status at face value as "misconfigured" without running the ARP/ping differential against a known-good host (the Node-RED box itself) — prompt them toward the control comparison in Phase A step 3 if they get stuck.
