# Partial Halbach Cylinder Magnet Array for Ion Trap Quantum Computing

## Motivation

The ABaQuS lab at Oxford is building a quantum computer using a chain of 8–10 Ba-137+ ions confined in a Paul trap. Each ion encodes a qubit in its internal energy levels, and a uniform magnetic field is needed to define the quantisation axis — splitting the Zeeman sublevels so that laser-driven quantum gates can address them coherently.

A key requirement is field uniformity. The ions are separated by ~5 µm over a total chain length of ~50 µm, and any variation in the magnetic field between ions shifts their qubit transition frequencies relative to each other. For coherent multi-qubit operations, this frequency mismatch must be kept to the kHz level or below.

This project explores the design of a permanent magnet array combined with Helmholtz shimming coils to achieve this uniformity, starting from a flat linear array and iterating toward a partial Halbach cylinder geometry.

## Key results

| Geometry | Mean field (mT) | Variation over 50 µm | Qubit frequency shift |
|----------|-----------------|----------------------|-----------------------|
| Full cylinder (24 magnets) | 180.7 | 0.000109% | ~1.4 kHz |
| Partial cylinder (21 magnets, 300° arc) | 163.6 | 0.000112% | ~1.3 kHz |
| Partial cylinder + Helmholtz coils | 167.4 | 0.000109% | ~1.3 kHz |

The partial Halbach cylinder achieves ~1.3 kHz qubit frequency variation across the ion chain while preserving a 60° optical access gap for laser cooling and detection beams. This is approximately 2500× more uniform than a flat linear magnet array at the same distance.

## Running the simulation

```bash
cd simulation
pip install -r requirements.txt
python halbach_simulation.py
```


### Magnet arrangement

21 diametrically magnetised N52 neodymium cylinders (6 mm diameter × 30 mm long) are arranged in a 300° arc at a radius of 25 mm from the bore centre. The magnets follow the Halbach magnetisation pattern: for a magnet at angular position *a*, the magnetisation direction is 2*a*. This "double rotation" causes the magnetic field to concentrate uniformly inside the bore while cancelling on the outside.

The 60° gap at the top of the arc provides optical access for the laser beams needed to cool, manipulate, and detect the ions. The physical optical window is approximately 42°, reduced from 60° by the magnet radius and a 1 mm wall margin at each gap edge.

### Why a cylinder, not a flat array?

The project began with a flat linear Halbach array (8 magnets in a row) and iterated toward a cylindrical geometry. The key insight is that a perfect Halbach cylinder produces an analytically uniform field inside the bore — the uniformity is guaranteed by symmetry, not by being far from the magnets. A flat array has inherent ripple from the discrete magnet spacing, and the field decays rapidly with distance from the surface.

| Geometry | Field at ion position | 50 µm variation |
|----------|----------------------|-----------------|
| Flat array (8 × N52, z = 5 mm) | ~150 mT | ~0.28% |
| Partial cylinder (21 × N52) | 163.6 mT | 0.000112% |

The cylinder is ~2500× more uniform at the ion chain, despite using similar total magnet volume.

### Helmholtz coils

A pair of Helmholtz coils provides active field tuning without moving the permanent magnets. Each coil consists of 49 turns of AWG 24 enamelled copper wire (0.51 mm diameter) wound in a 7 × 7 configuration (7 radial layers, 7 axial layers) on a 3D-printed bobbin.

The coils are oriented along the x-axis, aligned with the Halbach field direction at the bore centre. This ensures the coil field adds directly to the permanent magnet field rather than introducing a perpendicular component. The Helmholtz condition (coil separation equals effective winding radius) is satisfied at a separation of 11.75 mm.

#### Distributed winding model

Rather than approximating each coil as a single current loop at the nominal radius, the simulation models all 49 individual turns at their physical positions. Each turn sits at a specific radial distance from the bobbin axis (determined by its layer) and a specific axial offset (determined by its position within a layer). This captures the finite extent of the winding cross-section and produces more accurate field predictions than the single-loop approximation.

```python
for i_rad in range(n_radial):
    for i_ax in range(n_axial):
        r = core_radius + (i_rad + 0.5) * wire_d
        axial_offset = (i_ax - (n_axial - 1) / 2) * wire_d
        # Create a Circle source at this exact position and radius
```

The effective (mean) coil radius is used for the Helmholtz separation calculation:

```
eff_r = core_radius + (n_radial × wire_d) / 2
```

### Qubit frequency impact

For Ba-137+ with nuclear spin I = 3/2, the ground state 6S₁/₂ splits into hyperfine levels F = 1 and F = 2. The first-order Zeeman shift for a magnetically sensitive transition (m_F ≠ 0) is:

```
Δf = g_F × (μ_B / h) × m_F × ΔB
```

With g_F = 1/2 for the F = 2 ground state and μ_B/h ≈ 14 GHz/T:

```
Δf/ΔB = 0.5 × 14 MHz/mT = 7 MHz/mT
```

At 163.6 mT with 0.000112% variation: ΔB ≈ 0.000183 mT, giving ~1.3 kHz frequency shift across the chain. This is within the regime where coherent multi-qubit gates are feasible..

For the ground-level clock transition (m_F = 0 → m_F = 0, ~8 GHz splitting), the sensitivity is second-order in B, making it even more tolerant of field non-uniformity. The metastable-level qubit has a larger g-factor and is the most sensitive encoding to field variations.

## Mechanical design

### Design parameters

| Parameter | Value |
|-----------|-------|
| Bore inner radius | 21.5 mm |
| Magnet centre radius | 25 mm |
| Housing outer radius | 30 mm |
| Housing length | 30 mm |
| Magnet dimensions | 6 mm dia × 30 mm long |
| Physical optical gap | ~24° |
| Coil effective radius | 11.75 mm |
| Coil separation | 11.75 mm |

### Assembly components

The housing is a 3D-printed PLA partial cylinder with 21 channels at r = 25 mm for the magnets. The magnets are fully embedded in the housing wall (inner edge at 22 mm, bore wall at 21.5 mm) and do not protrude into the bore.

Two end caps bolt onto the housing faces, retaining the magnets and providing mounting points for the coil supports. The coil brackets are mounted to the retaining caps. This keeps the bore centre clear for the ion trap and laser access.

### Magnet installation

The magnets are diametrically magnetised — the north-south axis runs across the diameter, perpendicular to the cylinder length. Each magnet body extends along the bore axis (z), but its magnetisation points sideways in the xy plane at angle 2*a* where *a* is its angular position.

Magnets should be installed sequentially around the arc, starting at 120° and working toward 60°. The forces between adjacent magnets are strong and oppose correct placement — hold each magnet firmly until fully seated.

## Discussion

### Wire routing and parasitic fields

Current-carrying leads produce their own magnetic field, which could disturb the uniform field at the ion position. Analysis showed that at 1 A and ~25 mm distance, a single lead wire produces ~0.008 mT — small compared to the 163.6 mT Halbach field, but potentially significant for the ~0.0002 mT uniformity budget.

The solution is twisted-pair routing: twisting the feed and return wires together with a ~5 mm pitch causes their fields to cancel at distances much larger than the twist pitch. Simulation of this effect confirms that twisted-pair wiring produces negligible field disturbance at the ion position, while a single untwisted wire introduces a measurable asymmetry.


### Temperature and remanence drift

N52 neodymium magnets have a temperature coefficient of approximately -0.12%/°C. At 1 A through the coils, resistive heating produces roughly 0.3 W per bobbin, causing an estimated 4–5°C temperature rise in still air. This shifts the permanent magnet remanence by ~0.5%, which is larger than the coil's contribution to the total field.

In a real experiment, this would be managed by thermal shielding between the coils and magnets, allowing the system to reach thermal equilibrium before data collection, or using active temperature compensation.

### Magnet tolerance sensitivity

If a single magnet is misaligned by 5° from its ideal Halbach angle, or is a weaker grade (N48 instead of N52), the field uniformity at the bore centre degrades. The sensitivity varies by magnet position — magnets near the gap edges have the largest effect because they have fewer neighbours to average out the error. This could be quantified with a perturbation sweep, rotating each magnet individually and recording the resulting variation.

### Gap angle optimisation

The 60° gap in the housing represents a design compromise. Sweeping the gap from 0° (full cylinder) to 150° with constant magnet angular density shows that field strength drops roughly linearly with gap angle, while uniformity at the bore centre is relatively insensitive up to ~90°. Beyond that, the missing magnets begin to significantly distort the field pattern inside the bore.

For Ba-137+, multiple laser beams at different wavelengths need optical access (493 nm for cooling, 650 nm for repumping, 532 nm and 614 nm for other transitions, and 1762 nm for the optical qubit). The 42° physical gap accommodates this while preserving >80% of the full-cylinder field performance.

### Scaling considerations

The Halbach cylinder field inside the bore is independent of absolute scale for a continuous magnetisation — doubling all dimensions preserves uniformity. For discrete magnets, the field strength at the bore centre scales roughly as 1/r for the ring radius, so making the assembly larger weakens the field. The current bore radius of 21.5 mm was chosen to leave space for a realistic ion trap assembly (blade-type Paul traps are typically 40–60 mm long including mounts). Shrinking the bore would strengthen the field but may not accommodate the trap hardware.
