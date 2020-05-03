# Drude Particles
For the drude particles to be recognised by prealpha, they have to belong to the same molecule type as their respective cores. _This might need resorting of the trajectory_. Two example trajectories for [BMIM][NTf2] are given in the folder Example_drudes - one with cartesian coordinates and one with velocities. Two general input files, drudes_vel.inp and drudex_xyz.inp, can be found in the parent directory where the executable is located. Both can be invoked from the command line:
> ./prealpha drudes_xyz.inp drudes_vel.inp

The first input file assigns drudes by checking closest distances. In the example the drude-atom distances are between 0.001 and 0.09 Angström. The drude assignment is not possible for a trajectory that contains velocities. Here, the drude particles have to be assigned manually, as shown in molecular_VEL.inp in the Example_drudes folder. The required section is conveniently printed when invoking 'show_drude' with cartesian coordinates, as in 'drudes_xyz.inp'.

# Estimating RAM
If you want to estimate how much RAM you need to store your entire trajectory, you can use the output of 'show_settings', such as in the example 'drudes_xyz.inp'. Since sequential read of the trajectory is requested, the program only reads the first step (there aren't more in the example anyway), but still calculates the required RAM for the whole trajectory. In the corresponding molecular input file 'molecular.inp' in the folder 'Example_drudes', you can see that 10000 steps were specified - this could be a trajectory of 10 ns, dumped every 1ps, for example. When prealpha is invoked with the example 'drudes_xyz.inp', the following lines are shown in the settings section:

>  Memory requirement for storage of entire trajectory in RAM:
>
>  3x30208x10000x4Byte =   3.4GB (single precision)

Since there are 90624 coordinates to store, each of them taking up 4 Byte of RAM in single precision, this makes 3.4GB for the whole trajectory. Note that the whole LAMMPS trajectory would take up about 13GB of RAM!

(yes, I know, there is virtual memory and there is RAM, which is not the same.)

# The BMIMTFSI example trajectory (xyz)
This trajectory - again - contains just one timestep. It is in xyz format, but that's not a problem since you can specifiy the box boundaries manually, as is done in `generalxyz.inp`. This time, a warning will be printed, because prealpha is not sure whether there are coordinates or velocities stored in the trajectory. The input file is used for three simple examples:
- Calculating the radius of gyration
- Dumping dimers
- Getting intra- and intermolecular contact distances.

These analyses are in the generalxyz.inp input file in the parent directory. Invoke with:
> ./prealpha generalxyz.inp

the 'gyradius' keyword also calculates the ensemble average of the maximum distance of any atom in a specified molecule from the centre of mass. Note that the contact distances are very expensive to compute - that's why the code is parallelised, and also 'commented out' in the input file (Everything after a 'quit' statement is ignored).

Feel free to play around with the keywords! For example, instead of the cation-anion dimers, try dumping anion-anion pairs with `dump_dimers T 1 1 1`, or try to print a snapshot of the whole box. Maybe also wrap the trajectory before printing the snapshot!