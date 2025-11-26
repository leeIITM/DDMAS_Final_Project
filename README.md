# DDMAS_Final_Project

## 📌 Abstract

This project develops a data-driven reduced-order model (ROM) for quasi-1D compressible flow through a converging–diverging nozzle, focused on unsteady inlet acoustic pulses and back-pressure oscillations. High-fidelity Euler simulations generate conserved-variable snapshots, which are compressed using Proper Orthogonal Decomposition (POD) to extract dominant flow structures.

Linear and Quadratic Operator Inference models are trained to learn reduced dynamics, with the quadratic formulation capturing nonlinear shock-driven behavior more accurately. As the data consist of varying dynamics, piece-wise Quadratic Operator Inference and Local Operator Inference methods are developed to handle flow regime variations.

The resulting ROM preserves mass, momentum, and energy while achieving significant computational savings — offering a fast and efficient alternative to full-order CFD for analyzing unsteady nozzle flow under hot-stage operating conditions.

