# CAN Bus Reference Devboard — Schematic Review

## Design Requirements

- **Bus speeds:** 250 kbps, 500 kbps (1 Mbps future)
- **Environment:** Automotive, high vibration (engine-mounted)
- **Temperature:** -40°C to 125°C (AEC-Q100/Q101/Q200)
- **Form factor:** Breadboard-compatible devboard with mounting hole
- **Termination:** None — termination belongs on the bus, not the node
- **Goal:** Minimize footprint, automotive-grade components throughout

---

## Review Items

### 1. Transceiver — SN65HVD232DR
- **Status:** DONE
- **Issue:** Commercial grade, rated to 85°C only. Not AEC-Q100.
- **Decision:** **MCP2562FD-E/SN** (Microchip)
  - 5V VDD, 1.8–5.5V VIO for MCU logic level translation
  - -40°C to +125°C (E suffix)
  - CAN FD capable, dominant timeout, ±8kV ESD on bus pins
  - STBY pin (labeled ENABLE) with internal pull-up — defaults disabled
  - LCSC: [MCP2562FD-E/SN](https://lcsc.com/product-detail/C124016.html) ~$0.71
- **Rejected:**
  - TCAN1044V-Q1 — requires 5V VCC, VIO not silent mode, no -Q1 3.3V option
  - TCAN337 — 3.3V native but not AEC-Q100, likely only -40 to 105°C
- **Header H3 (1x6):** TX, RX, +5V, GND, ENABLE, MCUV
- **Decoupling:** 100nF 25V X7R on VDD and VIO each
  - Part: YAGEO AC0402KRX7R9BB104 (AEC-Q200, 50V, 0402)
  - LCSC: [C2888326](https://www.lcsc.com/product-detail/C2888326.html) ~$0.002

### 2. Common Mode Choke — ACM2012-900-2P-T002
- **Status:** DONE
- **Issue:** Rated -40 to +85°C only. "Not recommended for new design" per TDK.
- **Decision:** **TDK ACT1210-110-2P-TL00**
  - AEC-Q200, -55 to +150°C, designed for CAN/FlexRay
  - 11µH, 300Ω @ 10MHz, 0.4Ω DCR, 300mA, 80V
  - Lowest inductance option — minimizes inductive flyback transients per TI SLLA271
  - LCSC: [ACT1210-110-2P-TL00](https://www.lcsc.com/product-detail/C694257.html)
- **Protection chain reordered per TI SLLA271 Figure 6:**
  - Old: Transceiver → Caps → Choke → Caps → ESD → TBU → TVS → Connector
  - New: Transceiver → ESD (ESDCAN02) → Choke (ACT1210) → TBU → Caps → TVS → Connector
  - Inner filter caps (CANC8-11) removed — ESD diode now clamps flyback

### 3. TBU Protectors — TBU-CA085-100-WH (CAND3/D4)
- **Status:** DONE — keeping current part
- **Decision:** **TBU-CA085-100-WH** (Bourns)
  - -55°C to +125°C, 850V peak impulse, 100mA trigger, ~15Ω series resistance
  - Not AEC-Q101, but meets temp range and is protected by other stages in chain
  - AEC-Q101 variants not available with EasyEDA parts
  - LCSC: [C720638](https://lcsc.com/product-detail/C720638.html) 893 in stock, $1.06
  - Bourns recommends pairing with OVP — SMB90XM surge arresters serve this role

### 4. Surge Arresters — SMB90XM (CAND1/D2)
- **Status:** DONE — replaced with Bourns GDTs
- **Issue:** Unknown Chinese manufacturer, not automotive grade, no AEC qualification
- **Decision:** **Bourns 2035-09-SM-RPLF**
  - 90V ±20% spark-over, 5kA surge (8/20µs), SMD 3.5x2.7mm
  - Tier-1 manufacturer, tighter tolerance than SMB90XM (±20% vs ±30%)
  - Serves as OVP for TBUs per Bourns recommendation
  - LCSC: [C720637](https://www.lcsc.com/product-detail/C720637.html) 2,782 in stock

### 5. ESD Protection — ESDCAN02-2BWY (CANU2)
- **Status:** DONE — keeping current part
- **Issue:** MCP2562FD has built-in ±8kV ESD. ESDCAN02 adds ±30kV. Now repositioned between transceiver and choke per TI SLLA271.
- **Decision:** **Keep ESDCAN02-2BWY** (ST Microelectronics)
  - AEC-Q101 qualified, -55°C to +175°C junction temperature
  - ±30kV ESD (air and contact discharge)
  - V_CL = 44V max — within MCP2562FD's ±58V bus fault tolerance
  - 3pF capacitance — negligible impact on signal integrity
  - 170W peak pulse power, 3A peak pulse current (8/20µs)
  - Dual-line (CANH + CANL) in SOT323-3L package
  - Serves dual purpose: bus ESD protection AND CMC flyback clamp
  - On an engine-mounted board, ±30kV margin over ±8kV is worth the ~$0.15

### 6. Bus Filter Capacitors — C3/C4 (was CANC6/C7)
- **Status:** DONE — reduced from 68pF to 47pF, upgraded to AEC-Q200 C0G
- **Issue:** Original 68pF values chosen for SN65HVD232. Capacitance budget analysis for MCP2562FD showed 68pF left zero margin against 100pF CL spec.
- **Capacitance budget per line:**
  - MCP2562FD CIN(CM): 20pF max
  - ESDCAN02-2BWY: 3.5pF max
  - ACT1210 CMC parasitic: ~2-5pF
  - PCB traces + connector: ~5-10pF
  - Bus cap (C3 or C4): 47pF
  - **Total: ~78-86pF** (under 100pF CL with margin for CAN FD)
- **Decision:** **Kyocera AVX 04025A470JAT2A**
  - 47pF, 50V, C0G/NP0, ±5%, 0402
  - AEC-Q200 (failure rate code "4" = automotive)
  - FLEXITERM tested -55°C to +125°C, 1000 cycles
  - C0G dielectric: zero voltage coefficient, no piezoelectric effect (critical for engine vibration)
  - LCSC: [C513318](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_Kyocera-AVX_C513318.html) 8,200 in stock, ~$0.004
  - Inner filter caps (CANC8-11) previously removed in item 2 — ESD diode clamps flyback

### 7. Connectors — H1, H3
- **Status:** DONE
- **Decision:** Standard 2.54mm header footprints, PCBs ordered without connectors
  - Automotive-rated headers soldered by hand after fabrication
  - Can be soldered in either direction for enclosure flexibility
