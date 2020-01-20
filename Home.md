# Major features
The main features of prealpha are explained here. There are many other small utilities which may be useful, too. These are explained in the section "input files".
Each of the following subsections is treated as a distinct feature with its own input file.
Some of the more demanding routines exist also in a parallelised version.
For most of these features, a number of switches are available.
These switches influence e.g. the print level, bin counts or steps to analyse.
Information about all possible switches is given in the section "input files".
## Dihedral Conditions:
Allows the user to specify a set of dihedral conditions to be fulfilled.
These could e.g. be the two dihedrals in NTf2 ('cisoid' vs. 'transoid'),
or some dihedrals along a side chain (= a certain conformation like 'all-trans').
It is possible to 'fold' the specified dihedrals (convenient for cisoid/transoid),
then on top of the range 'a' to 'b', also check for (360-b) to (360-a). Can be turned off.
For these conditions, the following analyses are available:
 - (Independent) incidences (or 'counts') for each specified dihedral
 - Dependent incidences, i.e. the 2D PES subset (only for 2 dihedrals)
 - For each timestep the share of fulfilled conditions (like, '42.0% transoid')
 - The intermittent binary autocorrelation function of the specified condition
  (from which e.g. the lifetime of 'cisoid' can be obtained)(PARALLELISED)
The encountered values of the specified dihedrals can also be exported in a separate file.
## Orientation correlation functions: (PARALLELISED)
Computes the reorientational time correlation function for a given vector.
The base and tip point of this vector is defined as fragment of a molecule (including single atoms)
Different legendre polynomials are available, and the computed quantity is Cl(t)=<Pl(u(t)*u(t=0))>
(u unit vector of fragment, P legendre polynomial of order l, t time shift)
see also equation (11.11.1) in 'THEORY OF SIMPLE LIQUIDS' (Hansen / McDonald), 4th edition.
Or, for ionic liquids, for example equation (2) in DOI: 10.1016/j.cplett.2007.03.084
## Velocity Correlation Coefficients:
Unlike most other modules, this one needs atomic VELOCITIES instead of coordinates.
Computes relative mean molecular velocity correlation coefficients based on:
Phys. Rev. E, 1994, 50, 1162–1170. DOI: 10.1103/PhysRevE.50.1162
No reference frame dependent properties are calculated (who needs these?).
Only two molecule types at once are supported currently.
The following quantities from this reference have been implemented:
 - RMM-VCFs, equation (4)
 - The integral and the normalised function C12(t)
Optionally, these self-contributions can also be computed:
 - lambdas(t), equation (8), for both specified particles (PARALLELISED)
 - The integral and the normalised functions C1(t) and C2(t)
 - Self-velocity correlations, eq (7), as well as C0(t)
 - All corresponding diffusion quantities based on eq (17)
 - The delta function as in eq (19)
 - The time-dependent delta function, calculated as delta(t)=C12(t)-C0(t)
 - A reference frame independent combination of distinct contributions Dd12
By that, everything in Table II. of the above reference is available.
Additionally, conductivities are printed:
 - Self, distinct and total contributions to the specific electrolytical conductivity
 - The same for the molar conductivity (based on total particle number - *2 for ILs)
 - Based on that, the predicted Haven Ratio in this framework of theory.
The equations for electrolytical conductivity can be found in:
J. Chem. Phys., 1993, 99, 3983–3989. DOI: 10.1063/1.466191
Note that quite a large number of averages has to be taken to obtain sensible values.
## Mean Squared Displacement: (PARALLELISED)
Calculates the mean squared displacement including a drift correction.
The diffusion coefficients obtained by that can be used for comparison with the VACFs.
Different projections can by chosen by which the displacement vector is to be multiplied.
This could be e.g. '1 1 1' (giving the 'standard' 3D diffusion coefficient),
or something like '0 0 1' (which would give only the component in z-direction).
Two print levels are available. Default is to only print:
 - The mean squared displacement <R²>
 - The mean displacement <R>
When the verbose print is requested, then the output additionally contains:
 - Drift corrected mean squared displacement <R²>-<R>²
 - All three components of the drift vector, <x>, <y>, and <z>
 - The number of averages taken to obtain these values.