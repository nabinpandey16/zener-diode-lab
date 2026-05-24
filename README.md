# Zener Diode Characteristics and Voltage Regulation

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange?logo=jupyter)

**Author:** Nabin Pandey  
**Affiliation:** Department of Physics, Tri-Chandra Multiple Campus, Tribhuvan University, Kathmandu, Nepal  
**Experiment No.:** 23 | **Course:** B.Sc. 3rd Year Physics  
**Date:** May 2026

---

## Abstract

This experiment investigates the voltage–current characteristics of a silicon Zener diode and its application as a voltage regulator. Two voltage regulation scenarios are studied: (i) output voltage response as a function of varying input voltage with a fixed load, and (ii) output voltage stability under varying load resistance at fixed input. The Zener breakdown voltage was experimentally determined to be **V_z ≈ 7.1–7.4 V**, consistent with the theoretical behavior of a heavily-doped p–n junction. Results confirm that the Zener diode maintains a stable regulated output voltage across a wide range of input voltage fluctuations (Vi > Vz) and load resistance changes (RL ≥ 2.5 kΩ), demonstrating its suitability for practical voltage regulation in electronic circuits.

---

## Theory

### 1. The Zener Diode

A Zener diode is a specially fabricated, heavily-doped silicon p–n junction designed to operate in the **reverse breakdown region** in a controlled and reproducible manner. Unlike ordinary diodes, the Zener diode maintains an approximately constant voltage (the Zener voltage, $V_z$) across its terminals once breakdown is reached.

The diode's I–V relationship in forward bias is described by the ideal diode equation:

$$I = I_0 \left( e^{V / \eta V_T} - 1 \right)$$

where $I_0$ is the reverse saturation current, $\eta$ is the ideality factor (≈ 1–2 for Si), and $V_T = k_B T / e \approx 26\,\text{mV}$ at room temperature is the thermal voltage.

### 2. Breakdown Mechanisms

Two mechanisms can cause reverse breakdown:

**Avalanche Breakdown** (dominates for $V_z > 5.6$ V): Under a large reverse electric field, conduction-band electrons are accelerated to sufficient kinetic energy to ionize lattice atoms by collision. The liberated electrons are themselves accelerated and create further ionizations — a multiplicative *avalanche process* — resulting in a sharp current surge.

**Zener Breakdown** (dominates for $V_z < 5.6$ V): At very high doping, the depletion region is so narrow that the electric field directly breaks covalent bonds via quantum tunneling (the Zener effect).

Since $V_z \approx 7.1$ V in this experiment, **avalanche breakdown is the primary mechanism**.

### 3. Voltage Regulation

In the regulator circuit (Fig. III), the Zener diode is connected in **reverse bias** in parallel with a load resistance $R_L$, and in series with a current-limiting resistance $R_s$.

The current through the series resistor is:

$$I_s = \frac{V_i - V_o}{R_s}$$

The Zener current is:

$$I_z = I_s - I_L = \frac{V_i - V_z}{R_s} - \frac{V_z}{R_L}$$

For regulation to occur, the condition $I_z > 0$ must hold, i.e.:

$$V_i > V_z \left(1 + \frac{R_s}{R_L}\right)$$

Once in the breakdown region, $V_o \approx V_z = \text{constant}$, regardless of fluctuations in $V_i$ or $R_L$.

**Line Regulation** quantifies sensitivity to input voltage changes:

$$\text{Line Regulation} = \frac{\Delta V_o}{\Delta V_i} \times 100\%$$

**Load Regulation** quantifies sensitivity to load changes:

$$\text{Load Regulation} = \frac{V_{o,\text{no-load}} - V_{o,\text{full-load}}}{V_{o,\text{no-load}}} \times 100\%$$

---

## Circuit Description

```
       Rs (1 kΩ)
Vi ───┤├───────┬──── Vo (regulated)
               │
              [Zener]  ║  RL (variable)
               │
              GND
```

- **Series resistor** $R_s = 1\,\text{k}\Omega$: limits current and drops excess voltage
- **Zener diode** (reverse biased): clamps output at $V_z$
- **Load resistor** $R_L$: simulates the circuit load

---

## Methodology

### Part A — Line Regulation (Varying Input Voltage)
- Fixed: $R_s = 1\,\text{k}\Omega$, $R_L = 3\,\text{k}\Omega$
- Variable: $V_i$ swept from 0 V to 12 V in 1 V steps
- Measured: $V_o$ at each step

### Part B — Load Regulation (Varying Load Resistance)
- Fixed: $R_s = 1\,\text{k}\Omega$, $V_i = 10\,\text{V}$
- Variable: $R_L$ swept from 0 to 4.5 kΩ
- Measured: $V_o$ at each load setting

Voltmeter precision: ±0.1 V (assumed systematic uncertainty)

---

## Results & Discussion

### Part A: Line Regulation

| Input Voltage (V) | Output Voltage (V) | Status |
|:-----------------:|:-----------------:|:------:|
| 0 – 8 | 0 → 6.7 | Pre-breakdown (linear rise) |
| 9 – 12 | **7.1 (constant)** | **Regulated** |

- Output rises linearly with input until $V_i \approx 9$ V
- Beyond that, $V_o$ locks at **7.1 V** — the Zener voltage
- Regulation ratio in the active region: $\Delta V_o / \Delta V_i \approx 0\%$

### Part B: Load Regulation

| Load Resistance (kΩ) | Output Voltage (V) | Status |
|:-------------------:|:-----------------:|:------:|
| 0 – 2.0 | 0 → 6.7 | Rising (insufficient load) |
| 2.5 – 4.5 | **7.1–7.4 (stable)** | **Regulated** |

- For small $R_L$, the Zener does not conduct sufficiently; $V_o$ rises with $R_L$
- Above $R_L \approx 2.5\,\text{k}\Omega$, output stabilizes at **~7.4 V**

### Experimentally Determined Zener Voltage

$$V_z^{\text{exp}} = 7.1 \pm 0.1 \, \text{V} \quad \text{(from line regulation)}$$
$$V_z^{\text{exp}} = 7.4 \pm 0.1 \, \text{V} \quad \text{(from load regulation)}$$

The small discrepancy (~0.3 V) between the two measurements is expected due to the dynamic resistance of the Zener ($r_z > 0$), which causes a slight voltage rise as load current decreases.

---

## Conclusion

The Zener diode successfully performs as a voltage regulator. Once reverse breakdown is reached (~9 V input), the output is clamped near $V_z \approx 7.1$–$7.4$ V and remains stable against both input voltage fluctuations and load resistance changes. The results are in excellent qualitative and quantitative agreement with the theoretical behavior of a Zener voltage regulator circuit.

---

## Repository Structure

```
zener-diode-lab/
│
├── README.md                          # This file
├── requirements.txt                   # Python dependencies
│
├── data/
│   ├── part_a_input_voltage_variation.csv   # Line regulation data
│   └── part_b_load_resistance_variation.csv # Load regulation data
│
├── notebooks/
│   └── experiment_analysis.ipynb     # Full analysis notebook
│
└── figures/                          # Generated plots (auto-saved by notebook)
    ├── iv_characteristic_schematic.png
    ├── part_a_line_regulation.png
    ├── part_b_load_regulation.png
    └── zener_circuit_diagram.png
```

---

## How to Run

```bash
# 1. Clone the repository
git clone https://github.com/nabinpandey16/zener-diode-lab.git
cd zener-diode-lab

# 2. Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Jupyter
jupyter notebook notebooks/experiment_analysis.ipynb
```

All plots will be saved automatically to the `figures/` directory.

---

## References

1. Boylestad, R. L. & Nashelsky, L. (2013). *Electronic Devices and Circuit Theory* (11th ed.). Pearson Education.
2. Sedra, A. S. & Smith, K. C. (2015). *Microelectronic Circuits* (7th ed.). Oxford University Press.
3. Streetman, B. G. & Banerjee, S. K. (2015). *Solid State Electronic Devices* (7th ed.). Pearson.
4. Millman, J. & Halkias, C. C. (1972). *Integrated Electronics*. McGraw-Hill.
5. Theraja, B. L. (2005). *A Textbook of Electrical Technology*, Vol. II. S. Chand.

---

## Suggested Figures for `figures/` Directory

| Filename | Description | Source |
|:---------|:------------|:-------|
| `iv_characteristic_schematic.png` | Standard Zener I–V curve showing forward and reverse regions | Generate via notebook |
| `part_a_line_regulation.png` | Vo vs Vi showing breakdown and regulated plateau | Generate via notebook |
| `part_b_load_regulation.png` | Vo vs RL showing saturation to regulated region | Generate via notebook |
| `zener_circuit_diagram.png` | Voltage regulator circuit schematic | Draw with `schemdraw` or source from Wikipedia (CC BY-SA) |

For the circuit diagram, you can find a CC-licensed image at:  
[Wikipedia: Zener diode](https://en.wikipedia.org/wiki/Zener_diode) — images licensed under CC BY-SA 3.0

---

*This experiment was conducted as part of the B.Sc. 3rd Year Physics Practical curriculum at Tri-Chandra Multiple Campus, Tribhuvan University.*
