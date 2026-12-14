# Surrogate-assisted Modified Polar Fox Algorithm for bracket mass minimization

Code accompanying the article "A Surrogate-Assisted Modified Polar Fox Algorithm for the Mass Minimization of Automotive Components under Fatigue Loadings" (Arif Binumeyr Çobanoğlu, A. Akkaya, C. Közkurt), submitted to *Structural and Multidisciplinary Optimization*.

The study minimizes the mass of an S235 steel automotive sheet bracket with eight geometric design variables (x1 to x8), subject to deformation, equivalent stress and fatigue life constraints. Finite element responses from Ansys Mechanical 2025 R1 are replaced by surrogate models (GPR, SVR, MLP) trained on a Latin hypercube design with in-fill points, and the surrogate is coupled with a Modified Polar Fox Algorithm (MPFA). PSO and GA are used for comparison.

## Contents

| Path | What it does |
|---|---|
| `notebooks/01_mpfa_gpr_cv_sobol_shap.ipynb` | GPR training with 5-fold cross-validation, actual vs predicted plots, Sobol and SHAP sensitivity analysis, MPFA-GPR optimization |
| `notebooks/02_mpfa_gpr_optimization.ipynb` | MPFA-GPR optimization run (final configuration) |
| `notebooks/03_mpfa_vs_pso_wilcoxon.ipynb` | MPFA-GPR vs PSO-GPR comparison over repeated runs, Wilcoxon signed-rank test |
| `notebooks/04_mpfa_vs_ga.ipynb` | MPFA-GPR vs GA-GPR comparison |
| `notebooks/05_mpfa_pso_ga_comparison.ipynb` | Three-way comparison of MPFA, PSO and GA with the GPR surrogate |
| `notebooks/06_mpfa_svr.ipynb` | MPFA with an SVR surrogate |
| `notebooks/07_mpfa_mlp.ipynb` | MPFA with an MLP surrogate |
| `notebooks/08_surrogate_convergence_comparison.ipynb` | Convergence curves of MPFA with the GPR, SVR and MLP surrogates |
| `notebooks/09_result_bar_charts.ipynb` | Bar charts comparing FEA and surrogate-based results |
| `data/LHS.csv` | Design-of-experiments dataset, 132 finite element runs (see `data/README.md`) |
| `data/optimization_outputs/` | Optimum designs written by notebooks 01 to 07 |
| `ansys/son.wbpz` | Archived Ansys Workbench project of the finite element model (open with File > Restore Archive) |
| `ansys/son_report.html` | Ansys Mechanical analysis report of the model |

The notebooks were written for Google Colab and keep their original outputs. Comments and printed messages are partly in Turkish.

## Requirements

Python 3.10 or newer and the packages in `requirements.txt`:

```
pip install -r requirements.txt
```

## How to reproduce

1. Put the dataset in the same folder as the notebook you run, named `LHS.csv` (each notebook reads `CSV_PATH = "LHS.csv"`). In Colab, upload `data/LHS.csv` to the session.
2. Run the notebook from top to bottom. Random seeds are fixed (`random_state = 42`), so cross-validation scores and optimization runs repeat.
3. Each notebook writes its figures and the optimal solution (`optimal_solution.csv` or a comparison CSV) to the working folder. The files obtained in the study are kept in `data/optimization_outputs/`.

The finite element model is provided as an archived Ansys Workbench project (`ansys/son.wbpz`, Ansys Mechanical 2025 R1), together with its analysis report (`ansys/son_report.html`). Running the notebooks needs only the dataset, not Ansys.

## Licence

See `LICENSE`.

## Citation

If you use this code, please cite the article above. Full citation details will be added after publication.
