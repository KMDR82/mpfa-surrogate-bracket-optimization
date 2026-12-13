# Dataset

`LHS.csv` holds the design-of-experiments samples used to train the surrogate models:
120 Latin hypercube points plus 12 in-fill (active learning) points, 132 rows in total.

Columns:

- `x1` ... `x8`: design variables (mm)
- `Tot-Deformation-Max`: maximum total deformation (mm)
- `Stress-Max`: maximum equivalent (von Mises) stress (MPa)
- `Life-Min`: minimum fatigue life (cycles)
- `Mass`: component mass (kg)
- `Volume`: component volume (mm^3)
- `Tot-Modal-Deformation-Max`, `Modal-Hz`: modal analysis outputs (not used in the optimization)
