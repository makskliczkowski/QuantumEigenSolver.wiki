# Hamiltonian Solver

This is the general solver for physical Hamiltonians. The work is in progress. Currently, the solver includes:
- ED solutions to multiple Hamiltonians on the Lattice or Hilbert space graphs. This includes standard spin systems and random Hamiltonians. The software also enables solutions to quadratic Hamiltonians with multithreaded correlation matrices calculation.
- Implementation of point and global symmetries for the systems.
- the variational Quantum Monte Carlo solver for ansatz ground (and excited) states with RBM and RBM-PP ansatzes. 

The plan for the future is to extend the solver via:
- more symmetries,
- more non-spin systems,
- additional ansatze for the NQS
- addition of DQMC at finite temperature.

Copyright 2024 <br> 
Maksymilian Kliczkowski <br> 
PhD candidate <br> 
Wroclaw University of Science and Technology <br> 
maksymilian.kliczkowski.at.pwr.edu.pl <br> 