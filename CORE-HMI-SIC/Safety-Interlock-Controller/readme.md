# Safety Interlock Controller

**Author:** Martin McCorkle ([@X1-McFly](https://github.com/X1-McFly))

![Safety Controller enclosure](sic.png)

The Safety Controller or SIC is a **hardware interlock controller** for the fischertechnik **Training Factory Industry 4.0 24V**. It watches the factory's safety inputs and can drop power or enable signals through relays. It does this in FPGA logic, and it doesn't depend on the PLC program, the IoT gateway, Node-RED, the fischertechnik cloud, or any network connection.

The enclosure mounts on the back of the [HMI Mount](../HMI-Mount/readme.md).

> ⚠️ **Not a certified safety device.** This is a teaching and lab interlock. It is **not** rated to IEC 61508 / ISO 13849 and it doesn't replace the factory's main power disconnect. Always follow the [Lab Hardware Notes](../../CORE-documentation/Lab%20Hardware%20Notes.md) safety rules: unplug the power supply before working on the system.

## Details

- **No network dependency.** The interlock logic runs entirely on the FPGA fabric. Ethernet, MQTT, OPC-UA and the cloud are not in the safety path.
- **Independent of the PLC.** If the S7-1500 program stops, crashes, or is being re-downloaded from TIA Portal, the interlock still works.
- **Fail-safe by default.** Relays are energized only while every interlock condition is healthy. Power loss, an FPGA reset, or an unconfigured FPGA de-energizes the relays and puts the factory in its safe state.

## Components

![Safety Controller components](sic_components.png)

| Component | Role |
|---|---|
| Digilent **Arty Z7** FPGA board | Runs the interlock logic (HDL in [`hdl/`](hdl/)) |
| Terminal Block Shield V1.0.0 | Screw terminals on the Arduino/chipKIT header for field wiring |
| 4-channel relay module | Switches the 24 V supply / enable lines that the interlock controls |
| DC power module | Powers the FPGA board and relay module from the factory supply |

> ⚠️ **Voltage levels:** The Arty Z7 I/O is **3.3 V**. Never connect a fischertechnik **24 V** signal straight to the FPGA. Every 24 V input needs level conversion (for example an optocoupler or a voltage divider plus clamp) before it reaches a terminal.

## Integration with the fischertechnik system

| Signal | Description |
|---|---|
| HMI IO |
| Relay outputs | |
| Power Supply | |
| HBW FSR Sensor | |
| Additional Sensors | |

Factory station abbreviations (SSC, HBW, VGR, DPS, MPO, SLD) are defined in the [main README](../../README.md#network).

## Folder layout

| Path | Content |
|---|---|
| [`hdl/`](hdl/) | FPGA HDL sources, testbenches, constraints and build scripts |
| [`models/`](models/) | 3D-printable enclosure parts (STL) |
| `sic.png` | Render of the mounted enclosure |
| `sic_components.png` | Render of the internal component layout |

## 3D-printed enclosure

| File | Part | Size X × Y × Z (mm) |
|---|---|---|
| `sic_p1_w_logo.stl` | Cover with embossed logo | 149.2 × 186.7 × 5.0 |
| `sic_p1_wo_logo.stl` | Cover, plain | 149.2 × 186.7 × 5.0 |
| `sic_p2.stl` | Enclosure body (component tray) | 149.2 × 186.7 × 45.5 |

Print **one** cover (with or without the logo) and the body. Use the same printer settings as the [HMI Mount](../HMI-Mount/readme.md#printer-requirements). PETG is recommended, since the enclosure sits next to powered electronics.