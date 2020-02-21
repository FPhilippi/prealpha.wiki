The trajectory is expected to be in lammps format.
For each timestep, there is a header and a body.
The header should look like this:

> ITEM: TIMESTEP
>
> 0
>
> ITEM: NUMBER OF ATOMS
>
> 20480
>
> ITEM: BOX BOUNDS pp pp pp
>
> 0 63.9223
>
> 0 63.9223
>
> 0 63.9223
>
> ITEM: ATOMS element xu yu zu

After this follows the body, consisting of one line per atom.
each line begins with the element label (e.g. 'C'),
followed by three floating point (=real) numbers.
Depending on the type of analysis you need, these have
to be either cartesian coordinates or velocities.
For cartesian coordinates, your lammps input file should include something like:
> dump TRAJECTORY all custom 1000 trajectory.lmp element xu yu zu
> 
> dump_modify TRAJECTORY element C F N O S C C C C H H N sort id

whereas for velocities, 'xu yu zu' has to be changed to 'vx vy vz'.
to obtain sensible results, consistent ordering is imperative.
This is the purpose of the second line given in the example above.
Important final note:
For performance issues, the format is not checked during read!

Note that an xyz trajectory can also be used for many analyses, and it is even possible to specify the box Volume manually using the Keyword cubic_box_edge.