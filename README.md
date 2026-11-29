# Reduced-Order Modeling of Quasi-1D Nozzle Flow

A numerical study of whether data-driven reduced models can reconstruct transient compressible nozzle flow when a shock moves through the domain.

![Saved validation plot comparing full-order and reduced-order exit velocity](assets/readme/nozzle-exit-validation.png)

## Numerical approach

The notebooks generate full-order snapshots of density, momentum, and total energy under time-varying boundary pressure. The solver uses central differences with artificial viscosity for shock stabilization. Proper orthogonal decomposition (POD) compresses snapshots into modal coordinates. Operator inference then fits dynamics in that reduced space and reconstructs the physical fields.

The global and piecewise experiments compare whole-domain and region-specific approximations. The local notebook uses a shock sensor to switch between fitted regime-specific maps. Shock motion makes a single low-dimensional basis less effective near sharp gradients, and unconstrained reconstructions can produce nonphysical values.

## Saved numerical results

A 12-mode train/test run in the main notebook reports the following relative L2 errors over its test window against the numerical full-order solution.

| Field | Relative L2 error |
|---|---:|
| Density | 3.54% |
| Momentum | 10.03% |
| Total energy | 9.42% |
| Velocity | 10.05% |
| Pressure | 10.44% |

A separate piecewise run reports appreciably different errors across its two regions. The notebooks are numerical comparisons with a full-order solver. Runtime speedup, experimental validation, and parameter generalization remain open.

## Files and usage

- [Main experiment notebook](code_repo/DDM_Project.ipynb) — full-order snapshots, POD, global and piecewise operator inference, and evaluation.
- [Local operator inference](code_repo/Local_OpInf.ipynb) — shock-regime switching and reconstruction.
- [Project report](ae23b102_Project_Report.pdf) · [Presentation](Reduced%20order%20modelling%20of%201D%20nozzle%20presentation.pdf) · [Archived plots](Plots.zip)

Open the notebooks in Jupyter with NumPy, SciPy, and Matplotlib. Run each notebook from its own clean kernel because experimental variants reuse state. The notebooks generate snapshots internally. Dependency versions and a fresh execution remain unverified.
