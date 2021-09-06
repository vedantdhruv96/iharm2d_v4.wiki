# No HARM done?

HARM (High-Accuracy Relativistic Hydrodynamics) is a second-order, Godunov-type, shock-capturing scheme that evolves the governing equations of GRMHD (General Relativistic MagnetoHydroDynamics) on a stationary spacetime. Variables are zone-centered, fluxes are computed at zone faces using the LLF (local Lax-Friedrichs) fluxes and magnetic fields are kept divergence-free (to machine precision) using a flux-interpolated constrained transport (CT) scheme as outlined in [Toth 2000](https://doi.org/10.1006/jcph.2000.6519). 

In principle, the above two statements are sufficient to implement HARM. But if this is one's first encounter with GRMHD, it can prove to be daunting. This wiki hopes to provide a gentle introduction to HARM, and GRMHD in general. This includes:

* A primer on the governing equations of GRMHD and the variables that are of interest
* The spacetime background and the geometry of the problem (Kerr in the case of accretion flows around rotating black holes)
* The quasi-linear formulation of hyperbolic PDEs (as it is in our case) and Godunov's scheme
* Reconstruction of zone-centered variables: Why and how?
* Riemann solvers, in particular, LLF fluxes.
* Flux-interpolated CT
* Fishbone-Moncrief torus: the most frequently used initial condition for modelling accretion flow in stationary, axisymmetric spacetimes.

This wiki is by no means exhaustive and doesn't aspire to be. The pages on numerical techniques, in particular, are iharm-centric. The interested reader may find the following texts helpful: https://doi.org/10.1016/0021-9991(90)90233-Q, https://doi.org/10.1007/s10714-014-1839-3, https://doi.org/10.1023/A:1026256231021

The documentation here and that found at the [AFD-Illinois/docs](https://github.com/AFD-Illinois/docs/wiki) should give the user a comprehensible view of the HARM algorithm, the coordinate systems available in `iharm` and the output.

# A GRMHD primer



# Spacetime and geometry

The most natural background to simulate accretion flows around rotating black holes is the Kerr spacetime. The line element for Kerr metric in the standard Boyer-Lindquist coordinates (t,r,θ,φ) is,

![equation](https://latex.codecogs.com/svg.image?ds%5E2%20=%20-%5CBig(1-%5Cfrac%7B2M%7D%7B%5CSigma%7D%5CBig)dt%5E2-%5Cfrac%7B4Marsin%5E2%5Ctheta%7D%7B%5CSigma%7Ddtd%5Cphi%20&plus;%20%5Cfrac%7B%5CSigma%7D%7B%5CDelta%5E2%7Ddr%5E2&plus;%5Crho%5E2d%5Ctheta%5E2&plus;%5Cfrac%7BA%7D%7B%5CSigma%7Dsin%5E2%5Ctheta%20d%5Cphi%5E2)

where ![equation](https://latex.codecogs.com/svg.image?%5CSigma=r%5E2&plus;a%5E2cos%5E2%5Ctheta), ![equation](https://latex.codecogs.com/svg.image?%5CDelta=r%5E2-2Mr&plus;a%5E2) and ![equation](https://latex.codecogs.com/svg.image?A=(r%5E2&plus;a%5E2)%5E2-a%5E2%5CDelta%20sin%5E2%5Ctheta). The GRMHD equations are invariant under the mass of the black hole and one often ignores 'M' when discretizing the governing equations. 'a' is the spin of the black hole and can take values, ![equation](https://latex.codecogs.com/svg.image?-1%5Cleq%20a%5Cleq%201). 

# iharm control flow

One can find the control flow in `iharm` [here](https://github.com/vedantdhruv96/iharm2d_v4/blob/main/files/iharm_control_flow.pdf).

# Formulation of hyperbolic PDEs and Godunov's scheme

# Reconstruction techniques

# Riemann solver: computing fluxes

# Divergence cleaning

# Inverting from U to P

# Fishbone-Moncrief torus