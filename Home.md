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

When one mentions GRMHD, the system under consideration involves electrically conducting fluids moving at high speeds in the presence of strong gravity, ie. we are looking at a combination of Euler's equations, Maxwell's equations and Einstein's field equations. An added simplification is when the fluid is a perfect electrical conductor. This approximation is known as _ideal MHD_ and can be equivalently described by the absence of electric fields in the frame of the fluid. We list the set of governing equations for GRMHD along with analogous non-relativistic equations, 

Conservation Law | Equation | Non-relativistic equivalent law | Equation
|:---:|:---:|:---:|:---:|
Conservation of particle number | ![equation](https://latex.codecogs.com/svg.image?%5Cnabla_%7B%5Cmu%7D(nu%5E%7B%5Cmu%7D)=0) | Conservation of mass | ![equation](https://latex.codecogs.com/svg.image?%5Cfrac%7B%5Cpartial%5Crho%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cvec%7B%5Cnabla%7D%5Ccdot(%5Crho%5Cvec%7Bv%7D)=0)
Conservation of energy and momentum | ![equation](https://latex.codecogs.com/svg.image?%5Cnabla_%7B%5Cmu%7DT%5E%7B%5Cmu%7D_%7B~%5Cnu%7D=0) | Conservation of momentum <br> Conservation of energy | ![equation](https://latex.codecogs.com/svg.image?%5Cfrac%7B%5Cpartial%5Cvec%7Bv%7D%7D%7B%5Cpartial%20t%7D%20&plus;%20%5Cvec%7Bv%7D%5Ccdot%5Cvec%7B%5Cnabla%7D(%5Cvec%7Bv%7D)%5C%20=%20-%5Cfrac%7B%5Cvec%7B%5Cnabla%7DP%7D%7B%5Crho%7D%20-%20%5Cvec%7B%5Cnabla%7D%5Cphi) <br> ![equation](https://latex.codecogs.com/svg.image?%5Cfrac%7B%5Cpartial%7D%7B%5Cpartial%20t%7D%5CBig(%5Cfrac%7B%5Crho%20v%5E2%7D%7B2%7D&plus;u%5CBig)%20&plus;%20%5Cvec%7B%5Cnabla%7D%5Ccdot%5CBig%5B%5CBig(%5Cfrac%7B%5Crho%20v%5E2%7D%7B2%7D&plus;u&plus;p%5CBig)%5Cvec%7Bv%7D%5CBig%5D%20=%20-%5Crho%5Cvec%7B%5Cnabla%7D%5Cphi%5Ccdot%5Cvec%7Bv%7D)
Maxwell's equation | ![equation](https://latex.codecogs.com/svg.image?%5Cnabla_%7B%5Cnu%7DF%5E%7B%5Cstar%5Cmu%5Cnu%7D=0) | Maxwell's equations (2) | ![equation](https://latex.codecogs.com/svg.image?%5Cvec%7B%5Cnabla%7D%5Ccdot%5Cvec%7BB%7D%20=%200) <br> ![equation](https://latex.codecogs.com/svg.image?%5Cfrac%7B%5Cpartial%5Cvec%7BB%7D%7D%7B%5Cpartial%20t%7D%20=%20-(%5Cvec%7B%5Cnabla%7D%5Ctimes%5Cvec%7BE%7D))

where n is the particle number density, u<sup>μ</sup> is the four-velocity of the fluid, T<sup>μ</sup><sub>ν</sub> is the MHD stress-energy tensor for a perfect fluid (inviscid, no shear stresses and zero heat conductivity) and contains information on the fluid's momentum and energy, F<sup>*μν</sup> is Maxwell's tensor whose components are the electric and magnetic field components (E and B respectively). The MHD stress-energy tensor for a perfect fluid takes the form,

![equation](https://latex.codecogs.com/svg.image?T%5E%7B%5Cmu%5Cnu%7D%20=%20(%5Crho%20&plus;%20u%20&plus;%20p%20&plus;%20b%5E2)u%5E%7B%5Cmu%7Du%5E%7B%5Cnu%7D%20&plus;%20(p%20&plus;%20b%5E2/2)g%5E%7B%5Cmu%5Cnu%7D%20-%20b%5E%7B%5Cmu%7Db%5E%7B%5Cnu%7D)

where ρ is the fluid density in its rest frame (also called 'fluid frame'), u is the fluid internal energy, p is fluid/gas pressure, b<sup>µ</sup> is the magnetic induction four vector defined as ![equation](https://latex.codecogs.com/svg.image?b%5E%7B%5Cmu%7D%5Cequiv%5Cfrac%7B1%7D%7B2%7D%5Cepsilon%5E%7B%5Cmu%5Cnu%5Calpha%5Cbeta%7Du_%7B%5Cnu%7DF_%7B%5Calpha%5Cbeta%7D) where ϵ is the Levi-Civita tensor, and ![equation](https://latex.codecogs.com/svg.image?b%5E2%20=%20b%5E%7B%5Cmu%7Db_%7B%5Cmu%7D). b<sup>µ</sup> is defined as  Physically, the spatial part of b<sup>µ</sup> corresponds to the magnetic field in the fluid frame.

Some comments about Maxwell's equations: 

(i) The equation written above in the table above implies divergence-free nature of the magnetic fields, ![equation](https://latex.codecogs.com/svg.image?%5Cvec%7B%5Cnabla%7D%5Ccdot%5Cvec%7BB%7D=0). This is because F<sup>*μν</sup> is completely antisymmetric which implies F<sup>*00</sup> = 0, which in turn implies the no-monopoles requirment. This is a constraint equation and numerical schemes do not naturally enforce it. Hence, an additional component of GRMHD codes or MHD codes for that matter, is divergence cleaning. More about this [here]().

(ii) The remaining two Maxwell's equations allow computation of the four-current, ![equation](https://latex.codecogs.com/svg.image?j%5E%7B%5Cmu%7D=%5Cnabla_%7B%5Cnu%7DF%5E%7B%5Cmu%5Cnu%7D). `iharm` uses a central difference scheme to compute the derivatives of the electromagnetic field tensor. It calculates the state of the primitives at half timestep to obtain the time derivatives. For this reason, it is not possible to compute j<sup>µ</sup> solely from the primitives stored in the dump file and `iharm` outputs j<sup>µ</sup> (`jcon`). [current.c](https://github.com/vedantdhruv96/iharm2d_v4/blob/main/core/current.c) handles this.

To complete the set of equations above, one needs an additional equation that relates the state variables. This is known as the equation of state and `iharm` uses an ideal gas equation of state, ![equation](https://latex.codecogs.com/svg.image?p%20=%20(%5Cgamma-1)u)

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