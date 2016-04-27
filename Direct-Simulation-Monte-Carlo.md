# Introduction

There are certain gaseous flows for which it is not suitable to use the Navier-Stokes-Fourier (NSF) equations in order to describe the gas' behaviour. The dimensionless Knudsen number, Kn = λ/L,  is used to determine the degree of gas rarefaction, where λ is the mean free path (the average distance a molecule/atom travels between successive inter-molecular collisions) and L is a characteristic length scale.

When Kn is small (Kn < 0.01), the gas can be considered a continuum and the NSF equations can be applied. When the Knudsen number is very large (Kn > 10), inter-molecular collisions become unimportant and the gas can be adequately described by free-molecular theory. In between, the transition Knudsen number regime presents a challenge because the Boltzmann equation must be solved. A popular method of simulating rarefied gas flows in the transition Knudsen number regime is direct simulation Monte Carlo (DSMC). DSMC is a stochastic particle-based method that emulates the physics of a real gas and returns a solution to the Boltzmann equation.

# Algorithmic Overview