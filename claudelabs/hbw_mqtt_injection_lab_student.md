# Lab Exercise — Student Version

**Exercise title:** Unauthenticated MQTT Command Injection Against the HBW Station
**Student name:** ____________________    **Date:** 2026-12-14

## Prerequisites

- [x] fischertechnik Industry 4.0 24V Training Factory, powered on, HBW station loaded and idle
- [x] Workstation on the same network segment as the Node-RED IoT gateway (Raspberry Pi) and MQTT broker
- [x] Node-RED editor reachable in browser (`http://<node-red-host>:1880`)
- [x] Node.js (or Python 3 + `pip install paho-mqtt`) installed on the workstation
- [x] No special credentials required — this exercise specifically targets the *absence* of authentication

## Objectives

- Diagnose why a Node-RED MQTT node is stuck in a "connecting" state and distinguish a configuration error from a network/host outage.
- Enumerate the network to locate the MQTT broker and identify other stations/devices on the segment.
- Use Node-RED's admin API to recover the live flow configuration (broker address, topic names, payload schema) without any prior documentation.
- Identify and exploit an unauthenticated MQTT→OPC-UA command path that lets a client on the network trigger a real PLC action (ordering a workpiece from the HBW) with no credentials.
- Execute the exploit safely, with an explicit human safety checkpoint before any command that actuates physical hardware.

## Steps

### Phase A — Diagnose the connection failure
1. Open the Node-RED editor and hover the MQTT node to confirm its status text (`connecting` vs. `disconnected`).
2. Run `Test-NetConnection -ComputerName <broker-ip> -Port 1883` from the workstation.
3. As a control, confirm the Node-RED host itself is reachable (`Test-NetConnection <node-red-ip> -Port 1880`) to rule out a workstation-wide network problem.
4. Run a raw `ping <broker-ip>` and check `arp -a` for an entry.
    - A `Destination host unreachable` reply plus no ARP entry means no device answered at that IP at all — this points to a missing/offline host, not a bad broker config.
5. Record the status: a perpetual `connecting` state (rather than `disconnected`/refused) is consistent with the TCP handshake never completing — the client retries forever because nothing answers.

### Phase B — Enumerate the network
1. Ping-sweep the subnet (`192.168.0.0/24`) to find live hosts.
2. For each live host, resolve reverse DNS / NetBIOS name and probe common ports (22, 80, 443, 1883, 8883, 8080, 18083).
3. Cross-reference `arp -a` MAC addresses against known OUIs (e.g., a Raspberry Pi Trading Ltd. prefix confirms the Node-RED/IoT-gateway host).
4. Confirm whether any host answers on 1883/8883 — if not, the broker is confirmed offline for now; re-check periodically.

### Phase C — Recover the flow configuration
1. Query the Node-RED admin API directly: `GET http://<node-red-ip>:1880/flows` (no authentication required in this deployment).
2. Parse the returned JSON for all `mqtt-broker` config nodes — record `broker`, `port`, and whether `usetls`/username/password are set.
3. Locate the tab/flow responsible for the target station (here: **"Order/Stock HBW"**).
4. Trace the `mqtt in` node subscribed to the station's command topic (`f/o/order`) forward through its wiring to see exactly what it does with the message (which function node it feeds, and what OPC-UA tag that function writes to).

### Phase D — Build the PoC
1. Write a small MQTT client with two modes:
   - **Sniff mode**: subscribe to `#` (or a specific topic) and log all traffic, to learn the real payload schema/values in use (don't guess field values — observe a real order going by).
   - **Inject mode**: publish a forged, well-formed JSON payload to the command topic, then subscribe to the station's state/ack topics to observe the system's reaction.
2. For the HBW station, the relevant topics are:
   - Command (write): `f/o/order` — JSON `{"type": "<workpiece type>", "ts": "<ISO-8601>"}`
   - Reaction (read): `f/i/order` (order state) and `f/i/state/hbw` (station state)

### Phase E — Safety checkpoint, then execute
1. **Before publishing anything to the command topic**, confirm out loud/in writing: broker is reachable, you are physically present at the rig, the HBW pick/place area is clear of hands and obstructions, and the station is not already mid-cycle.
2. Only after that confirmation, connect to the broker (no credentials needed) and publish the forged order.
3. Watch the reaction topics for confirmation that the station executed the forged command.

## Observations

- The MQTT broker accepted an anonymous connection with no username, password, or TLS — confirmed by successfully connecting and publishing without any credential exchange.
- After publishing `{"type":"RED","ts":"2026-12-14T20:31:21.932Z"}` to `f/o/order`, `f/i/order` reported `{"state":"ORDERED","type":"RED"}` within ~1.4 seconds.
- `f/i/state/hbw` transitioned from `code:1` to `code:2` shortly after, indicating the HBW physically began executing the fulfillment sequence in response to the forged message — i.e., the injected command produced a real physical action, not just a log entry.
- Multiple `ORDERED` messages continued to arrive over the following ~15 seconds — worth noting as a possible sign of repeated/queued processing on the PLC side; flag this to your instructor rather than assuming it's expected.
- No validation of the `type` field was ever observed between the MQTT message and the OPC-UA write — the Node-RED function node passes whatever string arrives straight through.

## Evidence

- [x] PoC scripts — saved to: `hbw_mqtt_poc.py` (Python/paho-mqtt reference implementation) and `hbw_poc_node\inject.js` (Node.js version actually executed)
- [x] Flow export used for recon — saved to: `%TEMP%\nodered_flows.json`
- [x] Terminal capture of the injection run (connect → publish ack → `f/i/order`/`f/i/state/hbw` reaction log)
- [x] Network diagnostic output (Test-NetConnection, ping, arp -a) establishing the initial outage finding

## Assessment

- Outcome (met objective? yes / partial / no): **yes**
- What worked: Full chain executed end-to-end — outage diagnosis, subnet enumeration, flow/config recovery via the unauthenticated admin API, and a working forged-command injection with observed physical effect on the HBW station.
- What did not, and how you responded: Python was not installed on the workstation (only a Microsoft Store app-execution-alias stub) despite the PoC being written in Python first; responded by porting the injector to Node.js (`mqtt` npm package), which was already available, and re-verified the exploit behaved identically.

Sign-off: ____________________    Date: ____________
