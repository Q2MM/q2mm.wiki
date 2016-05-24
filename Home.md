# Q2MM
### Quantum Guided Molecular Mechanics

Q2MM is a method for fitting parameters of molecular mechanics force fields. The current implementation, based on a number of Python scripts, uses reference data from quantum mechanical calculations, but addition of other types of data is feasible [reference here, how to?]. The starting point is an existing force field (default: MM3* in MacroModel [ref]), where only a subset of the parameters are refined. Q2MM includes specific tools to fit QM transition states as minima in the force field method [ref].

## Contents
1. Introduction
2. [Charges](Charges) 