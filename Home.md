Welcome to the SHARC-Surfgen wiki!

### Some theory notes

The dipole matrix is symmetric, and this is reflected correctly in how surfgen.f90 writes to QM.out. Note that this printed dipole matrix is not used in the trajectory calculations.

The derivative coupling matrix is antisymmetric. However, surfgen.f90 outputs a symmetric matrix. This inaccuracy does not affect the trajectory calculations, but you should want to make sure you understand the theory correctly.