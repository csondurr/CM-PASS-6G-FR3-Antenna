# CM-PASS: Chiral-Metasurface-Loaded Dielectric Pinching Antenna for 6G FR3 (10–12 GHz)

> **Intellectual Property & Reproducibility Notice:** This repository presents the high-level electromagnetic architecture, full-wave CST Studio Suite 2025 verification metrics, and publication-grade figures of the **CM-PASS** research project. To protect ongoing PhD+ / IEEE publication and patentable hardware IP, **CAD/CST project files, exact resonator/matching dimensions, fabrication tolerances, and manufacturing BOM/DFM packages are intentionally withheld.**

---

## 1. Executive Overview

**CM-PASS (Chiral-Metasurface-Loaded Dielectric Pinching Antenna System)** is a fully passive (**0 W DC power**), modular, snap-on near-field antenna architecture operating in the **6G FR3 upper mid-band (10–12 GHz)**.

Existing physical pinching-antenna prototypes in the literature rely on homogeneous dielectric blocks at 28/60 GHz that radiate **only linear polarization**, suffer from impedance discontinuities / open-stopband reflections, and experience severe downstream power starvation in multi-element cascades. **CM-PASS** addresses all four electromagnetic bottlenecks simultaneously using commercial off-the-shelf (COTS) lossy materials:

1. **Direct Linear-to-Circular Polarization (CP) Conversion:** Converts a guided linearly polarized dielectric waveguide mode directly into high-purity broadside Circular Polarization (**AR down to 0.81–2.13 dB**, **XPD up to 26.7 dB**) right at the detachable pinching clip.
2. **Passive Mechanical Helicity Switching ($\text{LHCP} \leftrightarrow \text{RHCP}$):** Simply flipping the detachable chiral metasurface clip by $180^\circ$ reverses the radiated polarization sense with **0.00 dB exact mirror symmetry**—requiring zero PIN diodes, varactors, or active phase shifters.
3. **Impedance-Matched Broadside Radiation & Graded Multi-Clip Cascading:** Combines a metallic backing reflector (Dielectric Image Guide), asymmetric inter-clip spacing, and graded coupling to achieve **$S_{11} \le -16.5\text{ to }-17.5\text{ dB}$** simultaneously with broadside CP radiation.
4. **Real-World Lossy COTS Physics (Zero Idealization):** All full-wave CST Studio Suite 2025 simulations incorporate real dielectric loss tangents (Virgin PTFE, Rogers RO4350B), Hammerstad–Jensen rough-copper effective conductivity ($R_q = 2.8\,\mu\text{m}$), Aluminum 6061-T6 reflector conductivity, and `-40 dB` solver convergence with detached clean ports.

---

## 2. Full-Wave CST Studio Suite 2025 Verified Performance

### A. Single Publication Model (`-40 dB`, 13-cpw Fine Mesh, Detached Clean Ports, Full Modal S-Matrix)
| Metric (at $f_0 = 11.00\text{ GHz}$) | Verified CST 2025 Value | Notes |
| :--- | :---: | :--- |
| **Input Reflection ($S_{11,\text{co}}$)** | **$-16.53\text{ dB}$** ($\text{VSWR} = 1.35$) | Continuous $-10\text{ dB}$ BW: **744 MHz** (`10.817–11.561 GHz`) |
| **Broadside Axial Ratio (AR)** | **$0.81\text{ dB}$** | Broadside $(90^\circ, 90^\circ)$ |
| **Cross-Pol Discrimination (XPD)** | **$26.67\text{ dB}$** | High CP purity |
| **Cross-Mode Leakage ($S_{2(1),1(2)}$)** | **$-19.64\text{ to }-30.60\text{ dB}$** | $< 1.1\%$ cross-mode power transfer |
| **Radiation / Total Efficiency** | **$62.12\%$ / $57.54\%$** | Includes real PTFE, RO4350B & rough-Cu ohmic losses |

### B. 3-Clip Tapered Array & Mechanical Helicity Reversal ($11.25\text{ GHz}$, 100% Real Lossy COTS)
| Configuration | $S_{11}$ (dB) | $S_{21}$ (dB) | Global 3D Peak Gain | Main-Beam AR (dB) | XPD (dB) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **3-Clip LHCP Nominal** | **$-17.54$** | $-14.81$ | **$+8.18\text{ dBic}$** LHCP (`+8.25 dBi`) | **$2.13$** | **$18.27$** |
| **3-Clip RHCP ($180^\circ$ Flipped)** | **$-17.54$** | $-14.81$ | **$+8.18\text{ dBic}$** RHCP (`+8.25 dBi`) | **$2.13$** | **$18.26$** |

---

## 3. Publication-Grade Verification Figures

### Circular Polarization, Mechanical Helicity Flip & Graded Coupling
![Circular Polarization, Helicity Flip, and Graded Coupling](figures/fig1_cst2025_cp_helicity_coupling.png)

### Loss-Compensated Cascaded Power Tapering ($N=3$ & $N=4$)
![Loss-Compensated Cascaded Power Tapering](figures/fig2_cascaded_power_tapering.png)

### Fine-Mesh Broadside CP, Global Peak Gain & S-Parameters
![Fine-Mesh Broadside CP and S-Parameters](figures/fig3_phase3_champion_broadside_cp.png)

### CST 2025 2D Near-Field $|E(y,z)|$ Distribution
![CST 2025 2D Near-Field Distribution](figures/fig4_cst2025_nearfield_focusing.png)

---

## 4. System-Level & Standards Compliance Highlights

- **SWaP-C Advantage:** **0 W DC power** (100% passive front-end) and **6×–10× lower unit cost** compared to active 11 GHz phased arrays, while eliminating the $>20\text{ dB}$ polarization-mismatch nulls of linearly polarized pinching antennas under 3D UE/UAV rotation.
- **Standards Audited:** **IEEE Std 145-2013** (antenna definitions), **IEEE Std 149-2021** (near-field/far-field measurement protocol), **IEEE Std C95.1-2019** (RF EMF safety at 11 GHz — fully compliant for indoor 6G FR3 small-cell TX powers), and **IPC-6012** RF PCB guidelines.
- **Literature Foundation:** See [`references.bib`](references.bib) for the verified DOI bibliography.

---

## 5. License & Contact

Copyright © 2026 **Cem Söndür** (`csondurr`). **All Rights Reserved.**  
Viewing and academic citation are permitted; reproduction, commercial use, or derivative hardware fabrication without explicit written permission is prohibited.
