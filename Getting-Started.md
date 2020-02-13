Start by cloning the directory:

`git clone https://github.com/FPhilippi/prealpha.git`

In the directory "prealpha", you can find the prealpha executable. You might need to add execution rights:

`chmod +x prealpha`

That's it already! You can now start using it. To get an idea of how the program is constructed, start with the examples, e.g. with

`./prealpha drudes_xyz.inp drudes_vel.inp`

This will give you an idea of the output and the structure of the program. You can also invoke the program without input file in the command line - it will assume that the input file is named 'general.inp'. The user interface of the program will be started if the current input file cannot be found.

If you're running prealpha on your favourite supercomputer, you might want to make use of parallelisation. It is strongly advised to load the trajectory into RAM, as almost all involved calculations become prohibitively slow if the sequential read is used. prealpha requires an absolute minimum amount of RAM to store the trajectories.