# Data

## `LHS.csv`

Design-of-experiments samples used to train the surrogate models (132 rows).
Each row is one finite element analysis of the bracket in Ansys Mechanical.

Columns:

- `x1` ... `x8`: design variables (mm)
- `Tot-Deformation-Max`: maximum total deformation (mm)
- `Stress-Max`: maximum equivalent (von Mises) stress (MPa)
- `Life-Min`: minimum fatigue life (cycles)
- `Mass`: component mass (kg)
- `Volume`: component volume (mm^3)

Row 2 is the current (baseline) design. Row 1 is the design with the largest pockets
(all variables at their upper bounds).

## `optimization_outputs/`

The optimum designs written by the notebooks, one file per notebook. Each file name starts
with the notebook that produced it, followed by the file name the notebook writes
(`optimal_solution.csv`, `optimal_solutions_comparison.csv`, and so on).

| File | Notebook | Content |
|---|---|---|
| `01_mpfa_gpr_cv_sobol_shap__optimal_solution.csv` | 01 | MPFA + GPR optimum |
| `02_mpfa_gpr_optimization__optimal_solution.csv` | 02 | MPFA + GPR optimum |
| `03_mpfa_vs_pso_wilcoxon__optimal_solutions_comparison.csv` | 03 | Best MPFA and PSO designs over the repeated runs |
| `04_mpfa_vs_ga__optimal_solutions_comparison_ga.csv` | 04 | MPFA and GA optimum designs |
| `05_mpfa_pso_ga_comparison__optimal_solutions_3way_comparison.csv` | 05 | MPFA, PSO and GA optimum designs |
| `06_mpfa_svr__optimal_solution.csv` | 06 | MPFA + SVR optimum |
| `07_mpfa_mlp__optimal_solution.csv` | 07 | MPFA + MLP optimum |

To rerun a notebook, place `LHS.csv` next to it (or set `CSV_PATH`). The notebook writes its
output file to the working directory under the original name.
