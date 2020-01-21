# Drude particles
For the drude particles to be recognised by prealpha, they have to belong to the same molecule type as their respective cores. This might need resorting of the trajectory. Two example trajectories for [BMIM][NTf2] are given in the folder Example_drudes - one with cartesian coordinates and one with velocities. Two general input files, drudes_vel.inp and drudex_xyz.inp, can be found in the parent directory where the executable is located. Both can be invoked from the command line:
> ./prealpha drudes_xyz.inp

> ./prealpha drudes_vel.inp

