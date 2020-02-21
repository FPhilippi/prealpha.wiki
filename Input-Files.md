# General input file:
The general input file is the main input file, located in the same folder as the executable.
It is possible to specify other names for the general input file as command line arguments. If no command line arguments are specified, then the name 'general.inp' will be assumed for the general input file.
When multiple general input files are specified, they will be invoked subsequently. Thus, invoking
> prealpha myinputfile*.inp

in a folder with the input files myinputfile1.inp, myinputfile2.inp, and myinputfile3.inp will tell prealpha to execute them one by one.
If the file / one of these files isn't found, then the program switches to user input.
Input files are read line wise, with the first 5 lines being reserved (and strictly fixed).
The content of these lines is:
 1. the filename of the trajectory, e.g. 'trajectory.lmp'
 2. the name of the molecular input file, e.g. 'mymolecule.inp'
 3. Path to the trajectory
 4. Path to the input files other than the general and molecular input files.
 5. Output folder path

Path names have to be enclosed in quotes ".
The body of the general input file is read line-wise, and the Program finishes when either 'quit' or the end of file is encountered.
Each line contains a switch/keyword, followed by an argument (if required)
Only the necessary information is read from any line, with the rest being ignored.
Be aware that keywords affect only the lines below them.
This is with the exception of sequential_read, trajectory_type and wrap_trajectory.
These latter three act on the whole analysis, no matter where specified.
Only their first occurence matters - everything afterwards is ignored.
An incorrectly formatted 'general.inp' is not tolerated (read the error messages).
Available switches are: (case-sensitive, everything is lowercase)
 - 'sequential_read':
    If true 'T', then the trajectory is read line by line.
    This is very slow, but requires only a minimum amount of RAM.
    Not recommended for mean-squared displacement, VACFs, reorientational correlation functions.
If false 'F', then the whole trajectory is read into RAM.
    This is the first switch that affects every line, not just the ones after it.
 - 'trajectory_type':
    expects either 'xyz' or 'lmp' as string input.
    This is the second switch that affects every line, not just the ones after it.
 - 'wrap_trajectory':
    Expects one logical. If 'T', then molecules are wrapped into the box.
    (based on their centre of mass. Might not be sensible for some analyses.)
    This is the third and last switch affecting every line.
 - 'parallel_operation':
    Turns parallelisation on (T) or off (F).
    Parallelisation is only available with 'sequential_read F'
 - 'set_threads':
    Sets the number of threads to use. 'set_threads 0' uses all available threads.
 - 'error_output':
    Turns error output on (T) or off (F).
 - 'time_scaling':
    Takes an integer value, by which the timestep is multiplied. For example
    specify 'time_scaling 1000' if your trajectory is dumped every 1000fs.
 - 'set_prefix':
    The specified prefix is prepended to the output files.
    Useful if, for example, the dihedral analysis is specified multiple times.
 - 'dump_example':
    Writes an xyz file of every specified molecule type into the output folder.
    Can be used to extract the atom numbers for the dihedral analysis.
 - 'dump_snapshot':
    Expects an integer and a logical and dumps the specified timestep as .xyz file.
    If the logical is 'T', then every molecule is written into a separate file.
 - 'dump_split':
    Splits the trajectory into separate files for every molecule type (centred to centre of mass!).
 - 'dump_single':
    Writes a trajectory containing just one single molecule.
    This keyword expects a logical, followed by four integers in the same line:
    If the logical is 'T', then the molecule is centred to its centre-of-mass.
    The first and second integers specify the first and last timestep to write.
    The third and fourth integers are the molecule type index and the molecule index, respectively.
 - 'dump_cut':
    like dump_single - but the surrounding molecules are also written.
    This keyword expects a logical, followed by four integers and one real in the same line:
    If the logical is 'T', then the molecule is centred to its centre-of-mass.
    The first and second integers specify the first and last timestep to write.
    The third and fourth integers are the molecule type index and the molecule index, respectively.
    The real number defines the cutoff for centre-of-mass distance for exporting molecules
    Note that the properly wrapped mirror images of the closest encounters are given.
 - 'convert':
    converts the given trajectory to a centre-of-mass trajectory (per specified molecule type).
    i.e. only the centres of mass for the molecules are printed instead of the atoms.
    This keyword expects a logical. If (T), then a new, modified molecular input file is written as well.
 - 'temperature':
    Computes the instantaneous temperature of a particular molecule type.
    This keyword expects exactly three integers:
    The molecule type index, and the range of analysis, given as first step and last step.
    If a molecule type index of 0 is specified, then all molecule types are considered.
 - 'drude_temp':
    Computes drude, centre of mass, and total temperature of the whole box.
    This keyword computes equation (13), (14) and (15) in:
    J. Phys. Chem. Lett., 2019, 10, 7523–7530. DOI 10.1021/acs.jpclett.9b02983
    Support of drude particles requires them to be read in manually
    since the automatic drude particle assignment is only available for position trajectories.
    This keyword expects exactly two integers:
    The range of analysis, given as first step and last step.
 - 'gyradius':
    Computes the ensemble averages and standard deviations of radius of gyration
    radius of gyration squared, and maximum distance of any atom in a molecule from its centre of mass.
    This keyword expects exactly three integers:
    The molecule type index, and the range of analysis, given as first step and last step.
    If a molecule type index of 0 is specified, then all molecule types are considered.
 - 'show_settings':
    Writes settings and useful information to the standard output
 - 'show_drude':
    Writes detailed current information about drude particles.
 - 'verbose_output':
    Turned on (T) by default. If (F), then only very limited output is obtained.
 - 'time_output':
    Turns the timing on (T) or off (F).
 - 'quit'
    Terminates the analysis. Lines after this switch are ignored.
These keywords require separate input files (explained below):
 - 'rmm-vcf'       (requests feature 'Velocity Correlation Coefficients')
 - 'diffusion'     (requests feature 'Mean Squared Displacement')
 - 'dihedral'      (requests feature 'Dihedral Conditions')
 - 'reorientation' (requests feature 'reorientational time correlation')

# Molecular input file:
This file contains information about the system, located in the same folder as the executable
The first line is the number of timesteps
followed by the number of molecule types in the second line.
For every molecule type, the following information is read:
Charge - Number of atoms per molecule - number of molecules.
The program expects as many lines as there are molecule types.
Following this fixed section, the rest of the input file is read.
(Until either a 'quit' statement or the end of file are encountered)
In that free-format section, the following optional subsections can be placed:
 - 'masses':
    this keyword triggers the specification of custom masses.
    it expects an integer, which is the number of subsequent lines to read.
    This is only available for single lowercase letters (a,b,c,...,z).
    An exception is 'X', which is treated as drude particle.
    If e.g. the trajectory contains an anion of mass 123.4, abbreviated as 'a'
    and a cation of mass 432.1, abbreviated as 'c', then this section should be added:
>       masses 2
>       a 123.4
>       b 432.1
Furthermore, the support of drude particles can be turned on by adding:
>       masses 1
>       X 0.4
Note that drude particles are added to N,O,C,S,P,Li - but not H and F.
 - 'constraints':
    this keyword triggers the specification of custom constraints.
    it expects an integer, which is the number of subsequent lines to read.
    each of these subsequent lines has to contain two integers:
    First, the molecule type index, and second, the number of constraints.
 - 'drudes':
    This keyword is used to manually assign drude particles to their respective core.
    it expects an integer, which is the number of subsequent lines to read.
    each drude particle is assigned by giving three integers (per line):
    the molecule type index - atom index core - atom index drude.

The molecular input file can be **written automatically**! See also the corresponding section in 'Getting Started'!

# velocity correlation input file:
The two molecules to correlate have to be given in the first line.
'rmm-vcf' is given in the second line, indicating the type of analysis.
Switches are read from the following lines. Available are:
 - 'tmax':
    expects an integer, which is then taken as the maximum number of steps
    into the future for the autocorrelation function (the shift, so to say).
 - 'skip_autocorrelation':
    If yes (T), then only the cross-contributions are calculated.
 - 'sampling_interval':
    Expects an integer. Every so many steps will be used as origin to compute self-contributions.
    These are usually computationally more expensive, but need less averaging.
    Note that the printed tcf will always have the same time resolution as the trajectory..
 - 'quit'
    Terminates the analysis. Lines after this switch are ignored.

# diffusion input file:
The first line contains the expression 'msd', followed by the number of projections N.
The latter are read from the following N lines. The format of each line is:
x - y - z - number of the molecule type.
For the 'standard' 3D diffusion of molecule type 2, the line would thus be '1 1 1 2'.
After the projections have been specified, switches can be specified in an arbitrary order.
Available are:
 - 'tmax':
    Expects an integer, which is then taken as the maximum number of steps
    into the future for the mean squared displacement.
 - 'tstep':
    The given integer is taken as the step size. i.e. if 'tstep 10' is specified
    then only shifts by 1,10,20,...,tmax are computed.
 -  'print_verbose':
    If yes (T), then the detailed drift is printed, too.
 - 'quit'
    Terminates the analysis. Lines after this switch are ignored.

# dihedral input file:
The molecule type index (= the molecule to observe) is given in the first line.
The expession 'dihedrals', followed by the number of dihedral conditions, in 2nd line
For every dihedral condition follows one line, giving the atoms (in that molecule)
which are part of the dihedral, as well as the lower and upper bound.
'1 2 3 4 0.0 90.0' thus means that dihedral 1-2-3-4 has to be between 0 and 90 degrees.
Important: dihedrals are defined from 0.0° to 360.0°
ALL specified conditions have to be fulfilled simultaneously for the h operator to become true.
After the condition section, the following switches may follow:
 - 'tmax':
    Expects an integer, which is then taken as the maximum number of steps
    into the future for the intermittent binary autocorrelation function.
 - 'export':
    Requires one integer (the index of the molecule) as input.
    All specified dihedrals for this particular molecule will be exported in an output file.
    Note that 'export' can be specified more than once!
 - 'fold':
    If true (T), then apart from the dihedrals being in the range a to b
    also check for the range (360-b) to (360-a).
 - 'dump_verbose':
    If true (T), then also report PES subset population and <h> as a function of the timestep.
    also check for the range (360-b) to (360-a).
 - 'skip_autocorrelation':
    If true (T), then the actual autocorrelation analysis is skipped.
    This is useful if only the PES is required.
 - 'bin_count':
    Sets the bin count to the specified integer.
    e.g. 'bin_count 36' equals to binning in steps of 10°.
 - 'quit'
    Terminates the analysis. Lines after this switch are ignored.

# reorientation input file:
The molecule type index (= the molecule to observe) is given in the first line.
The expession 'reorientation' to request the appropriate analysis
A fragment is defined by the expression 'base' or 'tip', followed by the number of atoms in this fragment.
The immediately following line must contain a list of the atom indices in this fragment.
For example, these lines define atom 16 as the base fragment and atoms 1, 3 and 4 as the tip fragment:
  base 1
  16
  tip 3
  3 1 4
The two fragments *must* be defined, and they must appear before the quit statement (if applicable).
The following switches may be used as well:
 - 'tmax':
    Expects an integer, which is then taken as the maximum number of steps
    into the future for the time correlation function.
 - 'legendre':
    Expects an integer, which defines the order of the legendre polynomial to use.
 - 'sampling_interval':
    Expects an integer. Every so many steps will be used as starting point for the tcf.
    Note that the printed tcf will always have the same time resolution as the trajectory.
 - 'quit'
    Terminates the analysis. Lines after this switch are ignored.