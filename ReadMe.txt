# Reduced-Order Modeling of Quasi-1D Nozzle Flow

  
The first notebook contains data preparation the global OpInf model and the piecewise OpInf approach, which splits the nozzle domain into regions to handle shock-dominated dynamics.  
The second notebook implements Local Operator Inference, where operators are learned separately for different flow regimes.  
All models use conserved variables (ρ, ρu, ρE) to maintain physical consistency.    
Instructions for running: open each notebook in order and execute all cells.  
If stuck somewhere please do runall as some of the variables are repeatedly assigned for different approach. I have made my effort to avoid but in case any issues run from start
Results include reconstruction plots, error analysis, and comparisons with the full-order model.  
Dependencies: NumPy, SciPy, Matplotlib.
