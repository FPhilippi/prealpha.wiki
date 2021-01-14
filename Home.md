Note: noone reads the wiki, so these pages will no longer be updated from 2021 on. I collated the information in 'prealpha_manual.pdf'.

[prealpha](https://github.com/FPhilippi/prealpha) is a tool to analyse and process trajectories from molecular dynamics simulations.

When prealpha is invoked, any command line arguments will be treated as general input files.
For every valid one of these input files, the main program runs once.
The main program itself consists of two largely independent parts:

The first part is the user interface.
It starts only if no general input file could be found.
(This can also be one of those specified in the command line)

If there is a general input file, then the actual analysis starts,
and the general input file is read line by line.
During the analyis, no further input is required.
Errors in the general input file are not tolerated - if a line cannot be read, then the execution stops and an error is printed.
When a keyword linking to a separate input file is found,
then the corresponding module is invoked to read and run the separate input.
Some of the calculations are quite involved and might run for hours or days.
The required real time can be greatly reduced by using parallelisation.
Parallelisation uses the OpenMP library to share the workload.
To use the parallelisation, it is necessary to load the whole trajectory into RAM.
The reason is that the bottleneck is usually fileIO.