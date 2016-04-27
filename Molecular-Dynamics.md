# Introduction
There are many micro and nano flow problems where standard continuum fluid equations, such as the Navier-Stokes solutions,  are invalid. Examples include interfacial flows, non-continuum flows in nanopores and unknown constitutive relations in rheological fluids.  

Molecular dynamics (MD) is one method for simulating these problems. MD is a discrete, deterministic method that simulates the temporal and spatial dynamics of matter (solid, liquid and gas). Matter is explicitly modelled by atoms or molecules which move according to Newton's second law of motion and which interact together through _potentials_ or _force-fields_. 

# Algorithmic Overview
The MD implementation within mdFOAM is more complex than can be described in a single online page entry, however the basic MD method it employs can be.

If you consider a cubic box of side length _**L**_, filled with  _**N**_ molecules. In MD you start with an initial condition (at time _**t=0**_) that consists of specifying all positions (_**r_i**_), masses (_**m_i**_) and velocities (_**v_i**_), where _**i**_ is an index running over all molecules in the system, _**i = 1,2,...,N**_. Applying periodic boundary conditions is perhaps the simplest and widely-use boundary conditions (although mdFOAM can deal with non-periodic boundary conditions very easily). Periodicity is an important feature in several MD ensembles, since it allows modelling of an infinite system using a finite system of molecules, while maintaining conservation of mass, momentum and energy at the boundaries. 

Molecules move according to Newtonian laws based on forces they accumulate due to interacting with other molecules and any boundary conditions. Numerical integration can be carried out using a typical velocity-Verlet like time stepping scheme.

For a single time-step the simulation sequence computed by mdFOAM is as follows:

1. Update _half_ of the velocity for all **_N_** molecules in the simulation.
2. Update the position (_**r_i**_) of all molecules.
3. Create periodic _images_ of molecules external to the main cell.
4. Compute the intermolecular forces of all molecules using an appropriate **force field**.
5. Compute the acceleration (_**a_i**_) of all molecules.
6. Update the second half of the velocity for all _**_N**_ molecules based on the value of _**a_i**_.

mdFOAM provides a number of potentials as standard but is easily extended to include others due to the modular design ethos of OpenFOAM.