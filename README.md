# CAN Bus Reference Devboard

Automotive-grade CAN bus reference design for breadboard prototyping. Designed in EasyEDA for JLCPCB fabrication with LCSC-sourced components.

## PCB Preview

| Bus side | MCU side |
|----------|----------|
| ![Bus side](images/pcb-3d-front-bus-side.png) | ![MCU side](images/pcb-3d-front-mcu-side.png) |

![Protection chain closeup](images/pcb-3d-protection-closeup.png)

## Design Goals

- **Bus speeds:** 250 kbps, 500 kbps (CAN FD capable for future use)
- **Environment:** Automotive, high vibration (engine-mounted)
- **Temperature:** -40C to +125C, AEC-Q100/Q101/Q200 components throughout
- **Form factor:** Breadboard-compatible with mounting hole
- **Termination:** None -- termination belongs on the bus, not the node

## Protection Chain

```
MCU Header (H3) -> Transceiver -> ESD/TVS -> CMC -> TBU -> Caps -> GDT -> Bus Connector (H1)
```

Ordered per TI SLLA271 Figure 6 to prevent CMC flyback transients from reaching the transceiver.

## Bill of Materials

| Ref | Component | Part | Qualification | LCSC |
|-----|-----------|------|---------------|------|
| U2 | CAN FD Transceiver | Microchip MCP2562FD-E/SN | AEC-Q100, -40/+125C | C124016 |
| CANU2 | ESD Protection | ST ESDCAN02-2BWY | AEC-Q101, -55/+175C | -- |
| L1 | Common Mode Choke | TDK ACT1210-110-2P-TL00 | AEC-Q200, -55/+150C | C694257 |
| CAND3/D4 | Transient Blocking Units | Bourns TBU-CA085-100-WH | -55/+125C | C720638 |
| C3/C4 | Bus Filter Caps (47pF) | Kyocera AVX 04025A470JAT2A | AEC-Q200, C0G, 50V | C513318 |
| U3/U1 | Gas Discharge Tubes | Bourns 2035-09-SM-RPLF | 90V, 5kA | C720637 |
| C1 | VDD Decoupling (100nF) | YAGEO AC0402KRX7R9BB104 | AEC-Q200, X7R, 50V | C2888326 |
| C2 | VIO Decoupling (100nF) | YAGEO AC0402KRX7R9BB104 | AEC-Q200, X7R, 50V | C2888326 |
| H3 | MCU Header (1x6) | 2.54mm pin header | Hand-soldered, automotive rated | -- |
| H1 | Bus Connector (1x3) | 2.54mm pin header | Hand-soldered, automotive rated | -- |

## MCU Header (H3) Pinout

| Pin | Signal | Description |
|-----|--------|-------------|
| 1 | TX | Transmit data input |
| 2 | RX | Receive data output |
| 3 | +5V | Transceiver VDD supply |
| 4 | GND | Ground |
| 5 | ENABLE | Active low, internal pull-up (defaults to standby) |
| 6 | MCUV | VIO supply (1.8-5.5V, sets MCU logic levels) |

## Bus Connector (H1) Pinout

| Pin | Signal |
|-----|--------|
| 1 | CANH |
| 2 | CANL |
| 3 | GND |

## Project Files

- `Schematic_2026-03-10.pdf` -- Current schematic export from EasyEDA
- `review.md` -- Component review decisions and rationale
- `datasheets/` -- Datasheets for all active components
- `images/` -- PCB 3D renders and walkthrough video

## Fabrication

- PCBs ordered from JLCPCB without connectors
- Headers soldered by hand in either orientation for enclosure flexibility
- All SMD components sourced from LCSC
