# TrueCure

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25231968.svg)](https://doi.org/10.5281/zenodo.25231968)

**Dimensional compensation of curing moulds for composite parts.**

![Compensation of an L-profile tool: nominal tool surface, compensated tool surface and residual deviation of the cured part](figures/hero_compensation_3d.png)

*Compensation of an L-profile tool: nominal surface, compensated surface and residual deviation of the
cured part (deformation exaggerated ×5).*

Composite parts come out of the mould with a slightly different shape than the mould itself
(spring-in, warpage), because of thermal and chemical shrinkage during cure and the interaction
with the tool. TrueCure simulates the cure of the laminate on its mould, the demoulding and the
resulting shape deviation, and iteratively corrects the tool surface so that the cured part ends
up with the nominal geometry.

Developed at the Department of Aerospace Materials and Production (DMPA),
ETSI Aeronáutica y del Espacio, Universidad Politécnica de Madrid (UPM).

> **Status: under development.** The method works on simple geometries (flat plate, L-profile)
> but is not yet validated against experiments, and some cases do not converge yet (see
> [Current limitations](#current-limitations)). Interfaces and results may change.

## How it works

1. **Pre-processing:** the mould and part geometry are read from STEP and meshed. Laminate
   stacking and material data (IM7/8552, aluminium 6061 tool) come from YAML files.
2. **Cure simulation:** CalculiX with custom user subroutines: a cure-kinetics and
   cure-hardening (CHILE) material model (UMAT) with thermal expansion referred to gelation, plus
   exothermic heat generation (DFLUX). Part–tool interaction is modelled as bonded or as
   frictional contact.
3. **Demoulding:** the tool is removed and the part springs back.
4. **Deviation:** the normal deviation of the part face from the nominal shape is measured,
   after removing rigid-body motion.
5. **Compensation:** the tool surface is displaced opposite to the deviation (with a relaxation
   factor) and the loop is repeated until the deviation is below tolerance. The compensated tool
   surface is exported as a B-spline STEP surface.

## Results so far

All results are numerical (no experimental validation yet).

### Material model: spring-in of an L-profile vs. Radford's analytical estimate

The free-standing L-profile closes by 1.06° (cross-ply) and 0.69° (UD), within 1.7 % and 1.0 %
of Radford's formula integrated from gelation.

![Spring-in validation](figures/spring_in_validation.png)

### Compensation loop on a flat plate

40 × 40 mm unsymmetric plate [0,0,90,90] bonded to the tool. With a relaxation factor of 0.5 the
maximum deviation drops from 0.96 mm to 0.03 mm in four iterations.

![Flat plate convergence](figures/flat_plate_convergence.png)

Normal deviation of the cured plate after demoulding, on the nominal tool (max. 0.955 mm) and on the
compensated tool (max. 0.029 mm), same colour scale, rigid-body motion removed (deformation ×10):

![Flat plate deviation before and after compensation](figures/flat_plate_deviation_before_after_3d.png)

### Compensation loop on an L-profile

Cross-ply [0,90,90,0] L-profile (R = 5 mm, 40 mm flanges) on an aluminium tool. On the
uncompensated tool the part closes to 83.1°; after four iterations of compensation the deviation
is 0.047 mm (from 2.450 mm) and the angle is 90.15°.

![L-profile compensation](figures/L_profile_compensation.png)

Compensated tool surface after four iterations, coloured by the normal compensation displacement
(−0.16 to +1.00 mm); the grey wireframe is the nominal tool (deformation ×5). The compensation opens
the angle to counteract spring-in:

![L-profile compensated tool surface](figures/L_profile_compensated_tool_3d.png)

Normal deviation of the cured part after demoulding, on the nominal tool (max. 2.450 mm, spring-in
closes the angle) and on the compensated tool (max. 0.047 mm), same colour scale (deformation ×5):

![L-profile deviation before and after compensation](figures/L_profile_deviation_before_after_3d.png)

Evolution of the deviation over the compensation iterations:

![Animation of the L-profile deviation over the iterations](figures/L_profile_iterations.gif)

## Current limitations

- Only flat and L-shaped test geometries; geometry and some material data are assumed.
- With a relaxation factor of 1 the loop oscillates; the UD L-profile does not converge yet
  even with 0.5. An adaptive relaxation is planned.
- The fully coupled thermal + contact flat case does not converge yet.
- Ply orientations are not updated with the compensated tool slope.
- No experimental validation.
- Figures show deformations exaggerated for visibility; colour bars are in true mm.

## Code

The source code (Python pre/post-processing and compensation loop, CalculiX user subroutines,
test cases) will be published here once it is stable. It relies on CalculiX, Gmsh/OpenCASCADE,
NumPy and SciPy.

## Authors

- Daniel del Río Velilla (UPM)
- Fernando Sánchez Iglesias (UPM)

## License

[PolyForm Noncommercial License 1.0.0](LICENSE). Free for research, teaching and other
non-commercial use. Commercial use requires a separate licence from the author.

## How to cite

Paper in preparation. Until then, please cite this repository:

> del-Río-Velilla, D., Sánchez Iglesias, F. *TrueCure: dimensional compensation of curing moulds for composite parts*
> (2026) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25231968

```bibtex
@software{delriovelilla_truecure_2026,
  author    = {del-Río-Velilla, Daniel and Sánchez Iglesias, Fernando},
  title     = {TrueCure: dimensional compensation of curing moulds for composite parts},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25231968},
  url       = {https://doi.org/10.5281/zenodo.25231968}
}
```
