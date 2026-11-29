# Two-Stage Miller-Compensated CMOS Operational Transconductance Amplifier (OTA)

Design, compensation, and LTspice verification of a two-stage CMOS Operational Transconductance Amplifier (OTA) operating at a **1.8 V** supply[cite: 6]. The circuit uses a differential NMOS input pair with an active PMOS current-mirror load, a common-source second stage, and RC Miller frequency compensation ($C_c = 1\text{ pF}$, $R_z = 1\text{ k}\Omega$)[cite: 6].

## Repository Contents
* `OTA.asc` — Open-loop AC frequency response testbench (differential input excitation around $V_{cm} = 0.9\text{ V}$)[cite: 6].
* `OTA_slewrate.asc` — Closed-loop unity-gain buffer transient testbench for large-signal slew-rate measurement[cite: 13].
* `images/` — Schematic diagrams, AC Bode plots, and transient slew-rate waveforms.

## Circuit Specifications & Biasing
* **Supply Voltage ($V_{DD}$):** $1.8\text{ V}$[cite: 6]
* **Tail Bias Current ($I_{\text{bias}}$):** $20\,\mu\text{A}$[cite: 6]
* **Compensation Capacitor ($C_c$):** $1\text{ pF}$[cite: 6]
* **Nulling Resistor ($R_z$):** $1\text{ k}\Omega$[cite: 6]
* **Load Capacitor ($C_L$):** $2\text{ pF}$[cite: 6]
* **Device Models:** Level 1 CMOS ($V_{to,n} = 0.4\text{ V}$, $K_{p,n} = 200\,\mu\text{A/V}^2$, $V_{to,p} = -0.4\text{ V}$, $K_{p,p} = 100\,\mu\text{A/V}^2$, $\lambda = 0.02\text{ V}^{-1}$)[cite: 6]

## Transistor Sizing

| Transistor | Type | Role | Width ($W$) | Length ($L$) |
| :--- | :--- | :--- | :---: | :---: |
| **Mbias** | NMOS | Current mirror reference[cite: 6] | $10\,\mu\text{m}$[cite: 11] | $0.5\,\mu\text{m}$[cite: 11] |
| **M5** | NMOS | Differential pair tail current source[cite: 6] | $10\,\mu\text{m}$[cite: 11] | $0.5\,\mu\text{m}$[cite: 11] |
| **M1, M2** | NMOS | Differential input pair[cite: 6] | $10\,\mu\text{m}$[cite: 11] | $0.5\,\mu\text{m}$[cite: 11] |
| **M3, M4** | PMOS | Active current-mirror load[cite: 6] | $10\,\mu\text{m}$[cite: 11] | $0.5\,\mu\text{m}$[cite: 11] |
| **M6** | PMOS | Second-stage common-source amplifier[cite: 6] | $30\,\mu\text{m}$ | $0.5\,\mu\text{m}$[cite: 11] |
| **M7** | NMOS | Second-stage active current-sink load[cite: 6] | $30\,\mu\text{m}$[cite: 11] | $0.5\,\mu\text{m}$[cite: 11] |

## Simulated Performance Results

| Parameter | Simulated Value | Measurement Condition |
| :--- | :--- | :--- |
| **DC Open-Loop Gain** | **$117.05\text{ dB}$**[cite: 7] | Measured at $10\text{ Hz}$[cite: 7] |
| **Unity-Gain Bandwidth (UGB)** | **$7.12\text{ MHz}$**[cite: 7] | $C_c = 1\text{ pF}$, $C_L = 2\text{ pF}$[cite: 6] |
| **Phase Margin** | **$71.08^\circ$**[cite: 7] | Evaluated at UGB ($R_z = 1\text{ k}\Omega$)[cite: 6, 7] |
| **Positive Slew Rate ($\text{SR}^+$)** | **$19.15\text{ V/}\mu\text{s}$**[cite: 14] | $10\%\text{–}90\%$ step ($0.5\text{ V} \to 1.3\text{ V}$)[cite: 13, 14] |
| **Negative Slew Rate ($\text{SR}^-$)** | **$14.32\text{ V/}\mu\text{s}$**[cite: 14] | $90\%\text{–}10\%$ step ($1.3\text{ V} \to 0.5\text{ V}$)[cite: 13, 14] |

## How to Run
1. Open `OTA.asc` or `OTA_slewrate.asc` in **LTspice**[cite: 6, 13].
2. Click **Run** (`Simulate -> Run`).
3. Open **View -> SPICE Error Log** (`Ctrl + L`) to inspect the automated `.meas` outputs for DC gain, UGB, phase margin, and slew rate[cite: 6, 13].
