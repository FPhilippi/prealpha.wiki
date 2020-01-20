All output file, including structures, are written to the output folder specified in the general input file.
These files contain a header with variable names and the reference if necessary.
The names of the output files from a certain type of calculation are fixed.
This means that if you want to perform, say, two dihedral condition analyses,
the files will be overwritten. To avoid this, request a prefix such as 'cation_' in the general input file:

>set_prefix "cation_"
>
> correlation "inputfile_cation.inp"
> 
> set_prefix "anion_"
> 
> correlation "inputfile_anion.inp"

The 'timeline' printed in some files is obtained from timestep * time scaling factor.