# CM-PASS: Chiral-Metasurface-Loaded Dielectric Pinching Antenna for 6G FR3 (10–12 GHz)

[![Band](https://img.shields.io/badge/6G%20FR3-10%E2%80%9312%20GHz-0b3d91)](https://github.com/csondurr/CM-PASS-6G-FR3-Antenna)
[![Polarization](https://img.shields.io/badge/Polarization-LHCP%20%E2%86%94%20RHCP%20(Passive)-164e63)](https://github.com/csondurr/CM-PASS-6G-FR3-Antenna)
[![DC Power](https://img.shields.io/badge/DC%20Power-0%20W%20(100%25%20Passive)-2e7d32)](https://github.com/csondurr/CM-PASS-6G-FR3-Antenna)
[![Solver](https://img.shields.io/badge/Full--Wave-CST%20Studio%20Suite%202025-b45309)](https://github.com/csondurr/CM-PASS-6G-FR3-Antenna)

![CM-PASS 6G FR3 Passive Chiral-Metasurface Dielectric Pinching Antenna](figures/cover.jpg)

> **Intellectual Property & Academic Notice:** This repository documents the physical architecture, full-wave electromagnetic verification, and system-level engineering results of the **CM-PASS** research project by **Cem Sondur**. To protect ongoing academic publication and hardware IP, **CST/CAD project files, exact resonator and matching-network dimensions, fabrication tolerances, and manufacturing BOM/DFM packages are intentionally withheld.**

---

## 1. What Problem Does This Research Solve?

Next-generation **6G FR3 (7–24 GHz)** indoor wireless networks, industrial robotics, and UAV links require high-gain, low-cost, blockage-resilient antennas that can deliver signal directly to users in the **radiative near-field** without the high cost and thermal overhead of active phased arrays.

**Pinching-Antenna Systems (PASS)**—originally demonstrated by NTT DOCOMO at 60 GHz—route RF energy along a low-loss flexible dielectric waveguide (such as PTFE) and "pinch" (leak) radiation at desired locations by clipping a small dielectric element onto the waveguide. However, **all existing physical PASS prototypes suffer from four fundamental electromagnetic limitations:**

| Open EM Bottleneck in Existing PASS Literature | Why It Fails in Real 6G Systems | How **CM-PASS** Solves It |
| :--- | :--- | :--- |
| **1. Linear Polarization Only** | Homogeneous dielectric clips leak only the waveguide's linear mode; random 3D rotation of a handset or drone causes **>20 dB polarization nulls**. | **Chiral Metasurface Clip:** Directly converts the guided linear mode into high-purity **Circular Polarization (AR down to 0.81–2.13 dB, XPD up to 26.7 dB)** right at the clip. |
| **2. No Passive Polarization Control** | Switching between LHCP and RHCP normally requires PIN diodes, varactors, or active bias networks. | **0.00 dB Mechanical Helicity Flip:** Physically flipping the detachable clip by $180^\circ$ reverses **LHCP $\leftrightarrow$ RHCP** with exact symmetry and **0 W DC power**. |
| **3. Open-Stopband (OSB) Reflections & Bidirectional Loss** | Periodic clips at broadside reflect in phase (degrading $S_{11}$) and radiate bidirectionally ($\pm y$), wasting half the power. | **Dielectric Image Guide (DIG) + Asymmetric Spacing + Reactive Matching:** Flush Aluminum-6061 backing reflector forces unidirectional broadside radiation while suppressing reflections to **$S_{11} \le -16.5\text{ to }-17.5\text{ dB}$**. |
| **4. Cascaded Power Starvation** | On a multi-clip line, the first clip extracts most of the power, starving downstream clips ($>5.5\text{ dB}$ ripple). | **Loss-Compensated Graded Coupling:** Analytically synthesized and full-wave verified multi-clip coupling tapering equalizes radiated power across cascaded clips while accounting for real waveguide attenuation. |

---

## 2. How CM-PASS Works (Physical Architecture)

```mermaid
flowchart LR
    A["50-Ohm VNA / 6G FR3 TX\n(10–12 GHz)"] --> B["WR-90 / Tapered\nDielectric Launcher"]
    B --> C["Low-Loss Virgin PTFE\nDielectric Waveguide\n(Al-6061 Backing Reflector)"]
    C --> D["Passive Shunt\nMatching Collar\n(OSB Suppression)"]
    D --> E["Clip #1\n(Gentle Coupling)\nChiral Metasurface"]
    E --> F["Clip #2\n(Medium Coupling)\nChiral Metasurface"]
    F --> G["Clip #3\n(Strong Coupling)\nChiral Metasurface"]
    G --> H["Matched Absorber\nTermination\n(Zero End-Reflection)"]
    E -.->|Broadside LHCP / RHCP| I["Radiative Near-Field\n6G FR3 User / UAV Link"]
    F -.->|Broadside LHCP / RHCP| I
    G -.->|Broadside LHCP / RHCP| I
```

- **Zero Idealizations / Real-World COTS Physics:** Unlike abstract communication-theory PASS papers that assume lossless point sources, every full-wave **CST Studio Suite 2025** simulation in this project models real commercial materials:
  - **Waveguide Core:** Virgin PTFE ($\varepsilon_r = 2.08$, $\tan\delta = 0.0004$ at 10–11 GHz).
  - **Backing Reflector:** Aluminum 6061-T6 ($\sigma = 2.50 \times 10^7\text{ S/m}$).
  - **Detachable Clip Substrate:** Single-layer Rogers RO4350B ($\varepsilon_r = 3.66$, $\tan\delta = 0.0037$).
  - **Rough Copper Loss:** 1 oz electrodeposited copper with RMS surface roughness $R_q = 2.8\,\mu\text{m}$ modeled via the **Hammerstad–Jensen (1980)** effective conductivity ($\sigma_{\text{eff}} = 1.484 \times 10^7\text{ S/m}$, a realistic $3.9\times$ reduction from ideal smooth copper).
  - **Solver Rigor:** Time-domain solver converged to **$-40\text{ dB}$** at **13 cells/$\lambda$** fine mesh, with ports strictly detached from transverse open boundaries and full $4\times 4$ modal S-parameter extraction.

---

## 3. Full-Wave Verified Electromagnetic Results (CST Studio Suite 2025)

### A. Single Publication Model (`-40 dB`, 13-cpw Fine Mesh, Detached Clean Ports, Full Modal S-Matrix)
| Parameter (at $f_0 = 11.00\text{ GHz}$) | Verified Full-Wave Result | Engineering Significance |
| :--- | :---: | :--- |
| **Input Reflection ($S_{11,\text{co}}$)** | **$-16.53\text{ dB}$** ($\text{VSWR} = 1.35$) | Continuous $-10\text{ dB}$ impedance BW: **744 MHz** (`10.817–11.561 GHz`) |
| **Broadside Axial Ratio (AR)** | **$0.81\text{ dB}$** | Deep circular polarization purity at broadside $(90^\circ, 90^\circ)$ |
| **Cross-Pol Discrimination (XPD)** | **$26.67\text{ dB}$** | $>26\text{ dB}$ suppression of undesired orthogonal CP sense |
| **Cross-Mode Leakage ($S_{2(1),1(2)}$)** | **$-19.64\text{ to }-30.60\text{ dB}$** | $< 1.1\%$ unintended mode-conversion loss |
| **Radiation / Total Efficiency** | **$62.12\%$ / $57.54\%$** | Verified with all real dielectric & rough-copper losses included |

### B. 3-Clip Tapered Array & Mechanical Helicity Switching ($11.25\text{ GHz}$, 100% Real Lossy COTS)
| Configuration | $S_{11}$ (dB) | $S_{21}$ (dB) | Global 3D Peak Gain | Main-Beam AR (dB) | XPD (dB) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **3-Clip LHCP Nominal** | **$-17.54$** | $-14.81$ | **$+8.18\text{ dBic}$** LHCP (`+8.25 dBi`) | **$2.13$** | **$18.27$** |
| **3-Clip RHCP ($180^\circ$ Flipped)** | **$-17.54$** | $-14.81$ | **$+8.18\text{ dBic}$** RHCP (`+8.25 dBi`) | **$2.13$** | **$18.26$** |

---

## 4. Visual Verification & Key Findings

### Figure 1 — Circular Polarization, Mechanical Helicity Flip & Graded Coupling
Demonstrates (a) broadside Axial Ratio below the 3 dB IEEE CP threshold including mechanical air-gap tolerance, (b) exact mirror reversal between LHCP and RHCP upon physically flipping the clip, and (c) controllable power extraction fraction via clip geometry.

![Circular Polarization, Helicity Flip, and Graded Coupling](figures/fig1_cst2025_cp_helicity_coupling.png)

### Figure 2 — Loss-Compensated Cascaded Power Tapering ($N=3$ & $N=4$)
Compares uniform-coupling clips (which suffer from 5.5–6.2 dB downstream power starvation) against the CM-PASS loss-compensated tapering law, which equalizes radiated power per clip while accounting for real PTFE waveguide attenuation and a matched absorber termination.

![Loss-Compensated Cascaded Power Tapering](figures/fig2_cascaded_power_tapering.png)

### Figure 3 — Fine-Mesh Broadside CP, Global Peak Gain & S-Parameters
Shows the 12-cpw fine-mesh verification of the Al-6061-backed Dielectric Image Guide architecture, achieving up to $+9.72\text{ dBic}$ peak CP gain, $1.29\text{ dB}$ AR, and $0.00\text{ dB}$ full-array LHCP $\leftrightarrow$ RHCP symmetry.

![Fine-Mesh Broadside CP and S-Parameters](figures/fig3_phase3_champion_broadside_cp.png)

### Figure 4 — CST 2025 2D Near-Field $|E(y,z)|$ Distribution
Displays the full-wave 2D electric-field magnitude distribution above the dielectric waveguide at 11 GHz, illustrating near-field wave reconfiguration via axial clip positioning (*Slide-to-Focus*).

![CST 2025 2D Near-Field Distribution](figures/fig4_cst2025_nearfield_focusing.png)

---

## 5. System-Level Impact & Standards Compliance

- **SWaP-C Advantage:** Achieves **0 W DC power consumption** (100% passive ceiling/corridor front-end) and **6×–10× lower hardware cost** compared to conventional 11 GHz active phased arrays, while providing $>17\text{ dB}$ link margin for 256-QAM indoor 6G FR3 links at 5 m range.
- **Standards Audited:** Independently verified against **IEEE Std 145-2013** (antenna definitions & polarization sense), **IEEE Std 149-2021** (near-field/far-field & rotating-linear AR measurement protocols), **IEEE Std C95.1-2019** (11 GHz RF EMF exposure safety), and **IPC-6012** RF PCB manufacturing rules (including 11 GHz ENIG nickel-loss mitigation via Immersion Silver / OSP).
- **Verified Literature Base:** See [`references.bib`](references.bib) for the complete Crossref-verified bibliography.

---

## 6. Author & License

**Author:** Cem Sondur (`csondurr`)  
**Copyright:** © 2026 **Cem Sondur**. **All Rights Reserved.**  
Viewing and academic citation are permitted; reproduction, commercial use, or derivative hardware fabrication without explicit written permission is prohibited.
