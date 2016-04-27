# Introduction
There are many fluid (and solid) dynamics problems where a computational fluid dynamics approach is non trivial, invalid or unstable. Examples include multiphase flows, contact line dynamics, unknown boundary conditions, unknown constitutive relations, diffusion, non-equilibrium, discontinuities, confined problems (non-continuum effects), etc. 

Molecular dynamics (MD) is one method for simulating these problems. MD is a discrete, deterministic method that simulates the temporal and spatial dynamics of matter (solid, liquid and gas). Matter is explicitly modelled by atoms or molecules, which interact together through _potentials_. A potential between a pair of molecules can be conceptualised by an imaginary _spring_ connected between their midpoints. As the two molecules approach each other, the spring becomes stiffer, and the molecules experience a pair-wise repulsive force. When they move apart, the spring stretches so the molecules experience an attractive force. In a system of _**N**_ molecules, each molecule interacts with all other remaining molecules in the system through _**N-1**_ springs.

# Algorithmic Overview
The MD implementation within mdFoam is more complex than can be described in a single online page entry, however the basic MD method it employs can be.

If you consider a cubic box of side length _**L**_, filled with atomistic-type molecules. In MD you start with an initial condition (at time _**t=0**_) that consists of listing all positions (_**r_i**_), masses (_**m_i**_), velocities (_**v_i**_) and accelerations (_**a_i**_), where _**i**_ is an index running over all molecules in the system, _**i = 1,2,...,N**_. In order to enable CFD simulations mdFoam provides boundary conditions, in their simplest form these are standard periodic boundaries. Periodicity is an important feature in MD, since it allows modelling of an infinite system using a finite system of molecules, while maintaining conservation of mass, momentum and energy at the boundaries. 

Molecules move according to Newtonian laws based on forces they accumulate due to interacting with other molecules and any boundary conditions. Numerical integration is carried out using a typical velocity-Verlet like time stepping scheme.

For a single time-step the simulation sequence computed by mdFoam is as follows:

1. Update _half_ of the velocity for all **_N_** molecules in the simulation.
2. Update the position (_**r_i**_) of all molecules.
3. Create periodic _images_ of molecules external to the main cell.
4. Compute the intermolecular forces of all molecules using an appropriate **force potential **formulation.
5. Compute the acceleration (_**a_i**_) of all molecules.
6. Update the second half of the velocity for all **_N**_ molecules based on the value of _**a_i**_.

mdFoam provides a number of force potential formulations as standard but is easily extended to include others due to the modular design ethos of OpenFOAM.