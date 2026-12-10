# TCAD Analysis of Fin Dislocation Leakage in a 14-nm FinFET (Synopsys Sentaurus)

TCAD simulation of a **healthy** FinFET and a **defective** FinFET containing a fin-dislocation leakage path, using Synopsys Sentaurus (SDE + SDevice). The study compares OFF-state behaviour through electron density, current density, conduction-band profile and I<sub>D</sub>–V<sub>D</sub> characteristics.

The failure mechanism follows the experimental work of Ye et al., where stress-induced fin dislocation forms a source–drain leakage path in advanced FinFETs.

## Key Results

| Metric | Healthy | Defective |
|---|---|---|
| I<sub>off</sub> (V<sub>G</sub> = 0, V<sub>DS</sub> = 0.8 V) | ~4.2 × 10⁻¹¹ A | ~9.2 × 10⁻⁶ A |
| I<sub>off</sub> increase | – | 2.18 × 10⁵× (5.34 decades; paper ≈ 5) |
| I<sub>on</sub> (V<sub>G</sub> = V<sub>DS</sub> = 0.8 V) | ~5.7 × 10⁻⁵ A | ~7.2 × 10⁻⁵ A |
| I<sub>on</sub>/I<sub>off</sub> | ~1.4 × 10⁶ | ~7.8 |
| Source–channel barrier (conduction band peak at Z = −0.002 µm) | ~0.44 eV | ~0.02 eV (peak ≈ −0.07 eV, about 0.45 eV lower) |
| I<sub>D</sub>–V<sub>D</sub> at V<sub>G</sub> = 0 | Flat, ~10⁻¹¹ A | Resistor-like: ~25 kΩ at low V<sub>DS</sub>, ~87 kΩ average at 0.8 V |
| Peak electron current density (OFF state) | ~6.9 × 10¹ A/cm² | ~5.3 × 10⁷ A/cm² (in the pocket) |
| Electron density at fin bottom | Channel blocks electrons | Continuous ~10¹⁹ cm⁻³ band joining source and drain |

## Figures

### 1. Device structures: healthy vs defective
<p align="center"><img src="images/tcad-device-structures.png" alt="Healthy and defective FinFET structures" width="85%"></p>

The only difference is a 6 nm n-type phosphorus pocket at the fin bottom of the defective device.

### 2. Net doping (N<sub>D</sub> − N<sub>A</sub>)
<p align="center"><img src="images/tcad-net-doping.jpg" alt="Net doping, healthy and defective" width="90%"></p>

Left = healthy, right = defective. Top: 3D half-fin. Bottom: slice through mid-gate. Red = n-type, blue = p-type.

### 3. Donor concentration
<p align="center"><img src="images/tcad-donor-concentration.jpg" alt="Donor concentration, healthy and defective" width="90%"></p>

The donor-only map confirms the pocket is made of donor atoms and joins source to drain.

### 4. I<sub>D</sub>–V<sub>G</sub> at V<sub>DS</sub> = 0.8 V (log scale)
<p align="center"><img src="images/tcad-idvg-vds-0p8.jpg" alt="Id-Vg at Vds 0.8 V" width="85%"></p>

Red = healthy, green = defective. I<sub>off</sub> rises from ~4.2 × 10⁻¹¹ A to ~9.2 × 10⁻⁶ A (5.34 decades). The curves meet at high V<sub>G</sub>, so I<sub>on</sub> barely changes.

### 5. I<sub>D</sub>–V<sub>G</sub> at V<sub>DS</sub> = 0.05 V (log scale)
<p align="center"><img src="images/tcad-idvg-vds-0p05.jpg" alt="Id-Vg at Vds 0.05 V" width="85%"></p>

The defective device still leaks (~2 × 10⁻⁶ A) at low drain bias, and the leakage grows with drain voltage, as expected for a conducting path.

### 6. I<sub>D</sub>–V<sub>D</sub> at V<sub>G</sub> = 0
<p align="center"><img src="images/tcad-idvd.png" alt="Id-Vd at Vg 0" width="85%"></p>

Red = healthy, blue = defective. The defective device conducts from 0 V like a resistor (~25 kΩ at low bias).

### 7. Electron current density (OFF state)
<p align="center"><img src="images/tcad-current-density-3d.jpg" alt="3D electron current density" width="90%"></p>

<p align="center"><img src="images/tcad-current-density.png" alt="Current density, front slice" width="85%"></p>

Healthy peak ≈ 69 A/cm². The defective device shows a hotspot of ≈ 5.3 × 10⁷ A/cm² in the pocket, while the upper fin stays low because the gate still controls it.

### 8. Electron density along the source–drain cut
<table align="center">
<tr>
<td align="center"><img src="images/tcad-electron-density-side-healthy.jpg" alt="Electron density, healthy" width="100%"><br><em>Healthy</em></td>
<td align="center"><img src="images/tcad-electron-density-side-defective.jpg" alt="Electron density, defective" width="100%"><br><em>Defective</em></td>
</tr>
</table>

The defective device has a continuous band of ~10¹⁹ cm⁻³ electrons along the fin bottom, an electron bridge from source to drain.

### 9. Electron current density along the source–drain cut
<table align="center">
<tr>
<td align="center"><img src="images/tcad-current-density-side-healthy.jpg" alt="Current density, healthy" width="100%"><br><em>Healthy</em></td>
<td align="center"><img src="images/tcad-current-density-side-defective.jpg" alt="Current density, defective" width="100%"><br><em>Defective</em></td>
</tr>
</table>

Current flows through the electron bridge in the defective device.

### 10. Electron density, full device view
<p align="center"><img src="images/tcad-electron-density.png" alt="Electron density, healthy and defective" width="90%"></p>

### 11. Conduction band profile at the fin bottom
<p align="center"><img src="images/tcad-band-diagram.png" alt="Conduction band diagram" width="85%"></p>

Red = healthy, green = defective. The ~0.44 eV barrier in the healthy device collapses in the defective one, so electrons flow freely to the drain.

### 12. Simulation workflow
<p align="center"><img src="images/tcad-sentaurus-workflow.png" alt="Sentaurus Workbench" width="90%"></p>

## Tools

- Synopsys Sentaurus TCAD (T-2022.03-SP2)
- Sentaurus Workbench (project management)
- SDE (Sentaurus Structure Editor) for device structure
- SDevice for electrical simulation
- Sentaurus Visual / Inspect for plots

## Device Details

| Parameter | Value |
|---|---|
| Technology reference | 14-nm FinFET technology (as in the reference paper) |
| Gate length (L<sub>g</sub>) | 20 nm |
| Fin width | 7 nm (the paper also uses 11 nm) |
| Fin height above STI | 40 nm |
| Gate oxide thickness | 1 nm |
| Gate work function | 4.45 eV |
| Supply voltage (V<sub>dd</sub>) | 0.8 V |
| Source/Drain doping | n+ (donor), ≈ 1 × 10²⁰ cm⁻³ |
| Channel (fin) doping | p-type (boron), 1 × 10¹⁷ cm⁻³ |
| Sub-fin and substrate doping | p-type (boron), 1 × 10¹⁸ cm⁻³ |
| Physics models | Doping-dependent mobility, high-field saturation, surface mobility, SRH recombination, band-gap narrowing (drift-diffusion; Poisson and electron/hole continuity equations) |
| How the defect is modelled | A 6 nm thick n-type phosphorus pocket (≈ 4 × 10¹⁹ cm⁻³) at the fin bottom (Z = −0.006 to 0 µm) next to the STI corner, spanning source to drain. It represents dopants that spread along the dislocation. Peak doping reaches 1.0–1.4 × 10²⁰ cm⁻³ where the pocket overlaps the S/D. |
| Bias conditions | I<sub>D</sub>–V<sub>D</sub>: V<sub>G</sub> = 0, V<sub>D</sub> swept 0 to 0.8 V. I<sub>D</sub>–V<sub>G</sub>: V<sub>DS</sub> = 0.8 V and 0.05 V. |
| Simulation domain | Half fin (symmetry), AreaFactor = 2 to recover full-fin current |

The only difference between the two simulated devices is the n-type pocket. Fin, gate, oxide, STI and all other doping are identical.

## Repository Structure

```
finfet-fin-dislocation-tcad-sentaurus/
├── README.md
├── .gitignore
├── images/            # result plots and workflow screenshot
├── sde/               # structure generation files (healthy and defective)
├── sdevice/           # device simulation command files
└── results/           # exported plot data (optional)
```

## How to Run

1. Open Sentaurus Workbench and create or import a project with SDE and SDevice nodes.
2. Place the files from `sde/` in the SDE node and run it to generate the healthy and defective structures.
3. Run SDevice using the command files in `sdevice/` for the OFF-state I<sub>D</sub>–V<sub>D</sub> sweep.
4. Open the output files in Sentaurus Visual and Inspect to reproduce the plots.

## Reference

B. Ye, H. Zhu, L. Chen, J. Li, Q.-Q. Sun and D. W. Zhang, "Suppression of Stress-Induced Defects in FinFET by Implantation and STI Co-Optimization," *IEEE Transactions on Electron Devices*, vol. 68, no. 5, pp. 2587–2589, May 2021. DOI: [10.1109/TED.2021.3068241](https://doi.org/10.1109/TED.2021.3068241)

## Author

**Hitik Kumar Nayak** (M26EC017)
M.Tech, Microelectronics and VLSI, IIT Bhilai
[GitHub](https://github.com/HitikNayak) · [LinkedIn](https://www.linkedin.com/in/hitik-kumar-nayak/)

Project carried out together with **Rohan Maurya** (M26EC010) and presented to **Dr. Nitanshu Chauhan**, Assistant Professor, IIT Bhilai.

## Note

This repository contains TCAD simulations carried out at IIT Bhilai. The referenced paper is used for the physical mechanism and for comparison of results only. No figures from the paper are reproduced here.
