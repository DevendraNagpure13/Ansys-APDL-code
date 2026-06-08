# Modeling and Simulation of Wire Arc Additive Manufacturing (WAAM)

A finite element analysis (FEA) study comparing **Single-Wire WAAM (S-WAAM)** and **Twin-Wire WAAM (T-WAAM)** using Goldak's double ellipsoidal heat source model, implemented in ANSYS APDL.

---

## Overview

Wire Arc Additive Manufacturing (WAAM) is a direct energy deposition process that builds 3D metal parts layer by layer using a welding arc and consumable wire electrode. This project simulates the thermomechanical behavior of WAAM to predict:

- Temperature distribution during deposition
- Residual stress development (linearized equivalent stress)
- Structural deformation of the base plate and deposited wall

The simulation covers two configurations:

| Configuration | Description |
|---|---|
| **S-WAAM** | Single wire, one Goldak double-ellipsoidal heat source |
| **T-WAAM** | Twin wire (series), two overlapping Goldak heat sources |

---

## Background

### What is WAAM?

WAAM is a variant of Direct Energy Deposition (DED) that uses a welding arc (GMAW, TIG, or PAW) as the heat source and metal wire as feedstock. Key advantages over powder-bed processes:

- No chamber size limitation
- Lower equipment and feedstock cost
- High deposition rate — suitable for large structural components
- Suitable for repair of worn or damaged parts (e.g. turbine blades)

**Challenges:** residual stress, distortion, porosity, and geometrical inaccuracy.

### Heat Source Model

This project uses the **Goldak Double Ellipsoidal Heat Source** (Goldak et al., 1984), the most widely cited model in welding simulation literature. It distributes heat over a moving double-ellipsoid volume following a Gaussian profile:

$$q = \frac{6\sqrt{3} Q f_{f,r}}{a_{f,r} \, b \, c \, \pi \sqrt{\pi}} \exp\left(-3\left(\frac{x^2}{b^2} + \frac{y^2}{c^2} + \frac{\xi^2}{a_{f,r}^2}\right)\right)$$

where $\xi = z + v(\tau - t)$ accounts for the moving heat source, and $Q = \eta V I$ is the net heat input.

---

## Repository Structure

```
├── src/
│   ├── single_heat_source.apdl       # ANSYS APDL script — S-WAAM thermal analysis
│   ├── double_heat_source.apdl       # ANSYS APDL script — T-WAAM thermal analysis
│   ├── single_pressure_source.apdl   # ANSYS APDL script — S-WAAM structural analysis
│   └── double_pressure_source.apdl   # ANSYS APDL script — T-WAAM structural analysis
├── results/
│   ├── temperature_distribution/     # Contour plots — S-WAAM and T-WAAM
│   ├── equivalent_stress/            # Linearized stress plots
│   └── deformation/                  # Directional deformation plots
├── docs/
│   └── Modeling_and_Simulation_of_WAAM.pdf
└── README.md
```

---

## Simulation Parameters

### Heat Source Parameters (Goldak Model)

| Parameter | Value | Description |
|---|---|---|
| Current | 90 A | Welding current |
| Power | 1620 W | Arc power |
| Efficiency (η) | 0.8 (S-WAAM) / 0.7 (T-WAAM) | Arc heat transfer efficiency |
| a | 3 mm | Ellipsoid half-length (x) |
| b | 3 mm | Ellipsoid half-width (y) |
| cf | 1.5 mm | Front ellipsoid half-depth |
| cr | 4 mm | Rear ellipsoid half-depth |
| ff | 0.6 | Front heat fraction |
| fr | 1.4 | Rear heat fraction |
| Velocity | 5 mm/s | Torch travel speed |
| Welding time | 31 s | Total simulation time |
| Time step | 0.1 s | Increment |

### FEA Assumptions

1. Initial temperature: **25°C**
2. Material: **Structural Steel** (properties from ANSYS material library)
3. Arc heat source efficiency: **70–80%**
4. Convection applied separately to top, bottom, and wall surfaces
5. Radiation applied to all surfaces
6. Molten metal flow inside the weld pool is **neglected**
7. Deposition material is the **same as the base material**

---

## Key Results

### Temperature Distribution

- S-WAAM produces a clear double-ellipsoidal isothermal pattern consistent with the Goldak model geometry.
- T-WAAM produces a larger melt pool due to overlapping heat sources from the two electrodes in series.
- Temperature in the trailing section is higher during first-layer deposition (less surrounding material mass).

### Equivalent Stress

- Stress transverse to the welding direction follows an **M-shaped profile** near the centreline — consistent with experimental literature (Francis et al., 2016).
- Maximum stress occurs at the plate periphery due to clamping restraint.
- **T-WAAM develops higher stress** than S-WAAM owing to greater total heat input.

### Deformation

- Minimum deformation (maximum depression) occurs at the **end of the heat source path** in both S-WAAM and T-WAAM.
- Wall deformation is significantly higher than base plate deformation due to reduced material support at height.
- **T-WAAM shows greater deformation** than S-WAAM.
- Depositing successive layers in the same direction produces an **inclined wall** — alternating torch direction (bidirectional deposition) is recommended to maintain even wall geometry.

---

## How to Run

### Requirements

- **ANSYS Mechanical APDL** (tested workflow; any version supporting transient thermal + structural analysis)
- Newton-Raphson full solver (`NROPT, FULL`)

### Steps

1. Open ANSYS APDL and load your geometry/mesh.
2. Run the thermal analysis script for your chosen configuration:
   ```
   /INPUT, single_heat_source.apdl
   ```
   or
   ```
   /INPUT, double_heat_source.apdl
   ```
3. After thermal analysis completes, run the corresponding structural script to apply pressure loading and compute stress/deformation:
   ```
   /INPUT, single_pressure_source.apdl
   ```
4. Post-process results using ANSYS results viewer or export data for plotting.

### FEA Workflow

```
Geometry & Mesh
      │
      ├──► Thermal Analysis
      │         ├── Thermal properties + BCs
      │         ├── Goldak heat source (APDL loop)
      │         └── Transient thermal solution → Temperature history
      │
      └──► Structural Analysis
                ├── Temperature-dependent material properties
                ├── Gaussian pressure source
                ├── Thermal history as mechanical load
                └── Linear structure solution → Stress + Deformation
```

---

## References

1. Goldak, J., Chakravarti, A., & Bibby, M. (1984). A new finite element model for welding heat sources. *Metallurgical Transactions B*, 15(2), 299–305.
2. Ogino, Y., Asai, S., & Hirata, Y. (2018). Numerical simulation of WAAM process by a GMAW weld pool model. *Welding in the World*, 62(2), 393–401.
3. Guo, W., Francis, J. A., et al. (2016). Residual stress distributions in laser and gas-metal-arc welded high-strength steel plates. *Materials Science and Technology*, 32(14), 1449–1461.
4. Moinuddin, S. Q., & Sharma, A. (2017). Arc behavior study and its impact on residual stress and weld bead in anti-phase synchronized twin-wire GMAW.
5. Michaleris, P. (2014). Modeling metal deposition in heat transfer analyses of additive manufacturing processes. *Finite Elements in Analysis and Design*, 86, 51–60.

---

## License

This project is released for academic and research purposes. Please cite appropriately if used in publications.
