# First Steps
Start by cloning the directory:

`git clone https://github.com/FPhilippi/prealpha.git`

In the directory "prealpha", you can find the prealpha executable. You might need to add execution rights:

`chmod +x prealpha`

That's it already! You can now start using it. To get an idea of how the program is constructed, start with the examples, e.g. with

`./prealpha drudes_xyz.inp drudes_vel.inp`

This will give you an idea of the output and the structure of the program. You can also invoke the program without input file in the command line - it will assume that the input file is named 'general.inp'. The user interface of the program will be started if the current input file cannot be found.

# Molecule Recognition Module

You will get fed up quickly with writing molecular input files, especially if you have many different trajectories. However, there is a way to automatically write those. You need to specify '-r' in the command line, immediately followed by your trajectory file. For example:

`./prealpha -r./somedirectory/sometrajectory.lmp`

or

`./prealpha -rsometrajectory.lmp`

Will try to recognise molecules in 'sometrajectory.lmp'. Only the very first step of the trajectory is used, and lammps format is necessary (the box volume is required for Periodic Boundary Conditions). If you have very big molecules the molecule recognition might fail, because there is this one variable that speeds up things. Let me know if you have issues and I'll change it. However, keep in mind that I originally made the recognition module for debug purposes - it is not even remotely optimised, and eats a lot of virtual memory. Also, in later versions, you can leave a space:

`./prealpha -r sometrajectory.lmp`

The molecular input file are written in the same directory as the trajectory, i.e. in './somedirectory/' in the first example. That way, you can leave prealpha in one place.

# High Performance Computing
If you're running prealpha on your favourite supercomputer, you might want to make use of parallelisation. It is strongly advised to load the trajectory into RAM, as almost all involved calculations become prohibitively slow if the sequential read is used. prealpha requires an absolute minimum amount of RAM to store the trajectories - see the ["estimating RAM"](https://github.com/FPhilippi/prealpha/wiki/Examples#estimating-ram) section in "Examples" in this wiki on a short guidance how to calculate the required RAM.

Finally, when you have loaded your trajectory in the RAM, you might want to do some analyses on it - maybe even a few in parallel. Let's say you work on a node with 48 cores, and you have four trajectories to analyse. Before invoking prealpha (e.g. in your PBS script), you should set the corresponding environment variable to the desired number of cores, in our case 48/4=12:

`export OMP_NUM_THREADS=12`

It is good practise to *always* set this variable, and in addition, use the keywork 'set_threads'. If you're lazy, you can always add 'set_threads 0' to your general input file, as this will lead to prealpha taking all the threads specified in OMP_NUM_THREADS.

After that, you can invoke four instances of prealpha, and if you want redirect their output to certain output files. For that, you can use the "-d" command line argument of prealpha - if any of the command line arguments is -dsomestring, then the output from unit 6 (standard output) is redirected to a file named "somestring". In our example case, you could use:

`./prealpha general1.inp -d./output1/FORTRANLOG &`

`./prealpha general2.inp -d./output2/FORTRANLOG &`

`./prealpha general3.inp -d./output3/FORTRANLOG &`

`./prealpha general4.inp -d./output4/FORTRANLOG &`

`wait`

... which redirects the output into files called 'FORTRANLOG' in the folders output1 to output4. Ideally, these would be specified as output directory in the input files general1.inp to general4.inp, respectively.