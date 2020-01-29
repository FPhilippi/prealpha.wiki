prealpha should run stable, with most exceptional conditions being handled. The following error codes are currently implemented. If you don't understand an error, please report it.

1 divided by zero during vector normalisation

2 tried to calculated arcuscosinus of a number <-1 or >1

3 divided by zero during vector normalisation

4 Unknown Element - currently supported are H, F, N, O, C, S, P, Li and X as drude particles.

5 The general input file is not correctly formatted

6 couldn't allocate memory in initialise_molecular

7 molecular input file is not correctly formatted

8 couldn't deallocate memory in finalise_molecular

9 couldn't find trajectory file

10 mismatch in atom number between molecular input file and given trajectory

11 couldn't allocate memory in initialise_dihedrals or initialise_autocorrelation

12 User requested overwriting dihedral_member_indices by repeatedly calling initialise_dihedrals. Should be fine though.

13 mismatch in array size when invoking give_dihedrals.

14 input file for (auto)correlation module is not correctly formatted

15 couldn't deallocate memory in finalise_autocorrelation

16 couldn't allocate memory in initialise_autocorrelation

17 molecular input file doesn't exist

18 streaming general.inp not successful.

19 positive exit status while reading unit 7 (general.inp)

20 unknown input keyword in general.inp

21 autocorrelation.inp is not available

22 problem with memory allocation, unspecified.

23 probably with memory deallocation, unspecified.

24 problem when streaming autocorrelation input.

25 array bounds have been exceeded during binning procedure.

26 problem writing output, unspecified.

27 given unit already connected

28 tmax is larger than the number of timesteps available. (or smaller than 100)

29 Could not center molecules

30 diffusion.inp is not correctly formatted

31 diffusion.inp is not available

32 problem when streaming diffusion input.

33 invalid molecule_type_index

34 diffusion.inp is not correctly formatted

35 tstep is too large, has been reset to maximum permissible value

36 tmax is very small

37 trajectory is too short for the diffusion analysis.

38 couldn't open trajectory file

39 cannot invoke rmm-vcf with only one molecule type.

40 remind user to provide velocities.

41 Box volume not available

42 Invalid number of threads (parallelisation issue). Can be misused to set number of threads to permissible maximum.

43 Bad integer in user input

44 Bad Logical in user input

45 incompatible analyses requested!

46 Couldn't write input file for some reason.

47 nonstandard character

48 filename contains blanks

49 input string too long? might have been truncated

50 invalid user input, unspecified

51 unknown trajectory type

52 box is not charge neutral

53 check format of dump statement: couldn't find expression 'element'

54 could neither find 'xu yu zu' nor 'vx vy vz' in the trajectory header.

55 Be careful - unknown trajectory format!

56 mismatch between information stored in trajectory and requested analysis.

57 requested step out of bounds (less than 1, more than number of steps)

58 overwriting mass while reading molecular input file

59 negative mass has been specified

60 compromised format of masses section in molecular input file.

61 Failed reading the custom mass input - masses set to zero.

62 particle with vanishing mass detected.

63 Failed reading the custom constraints input - constraints removed.

64 compromised format of constraints section in molecular input file.

65 overwriting constraint while reading molecular input file

66 could not allocate memory to store filenames.

67 nonstandard character not accepted.

68 No useful filenames provided. reset to default

69 invalid molecule_index

70 element name mismatch while checking the first step.

71 couldn't read trajectory lines...

72 wrapping requested where it wouldn't make sense.

73 some genious requested wrapping velocities.

74 constraints not physical

75 more molecules specified to export than available.

76 molecule index has been specified twice / more than once

77 legendre polynomial not available

78 User requested overwriting fragment_list by repeatedly calling initialise_fragments.

79 couldn't allocate memory for fragment_list

80 atom_index out of bounds...

81 couldn't read base or tip atom input for fragments

82 invalid number of fragments

83 Cannot initialise fragments - not enough information.

84 Cannot read head of trajectory. (recoverable error)

85 Cannot read head of trajectory. (occurred while reading a snapshot - not recoverable)

86 lonely drude particle found :(

87 Failed reading the drude particles from molecular input file.

88 not all drude particles have been assigned.

89 using sequential read, which is always a bad idea. Buy some RAM.

90 t-value not available (student's t test)

91 this feature requires assigned drude particles.