## Fishbone-Moncrief torus (matter variables)

The [Fishbone-Moncrief](https://doi.org/10.1086/154565) (FM) torus is the ubiquitous initial condition for modelling compact radio sources such as M87* and SgrA*. It is a solution to the relativistic Euler equations in a stationary, axisymmetric background for an isentropic, axisymmetric, purely azimuthal flow. The solutions are parameterized by a constant angular momentum mass density ![equation](https://latex.codecogs.com/svg.image?l%20=%20u_%7B%5Cphi%7Du%5Et).

`iharm` sets 'l' by considering its value at the radius of maximum pressure (r<sub>max</sub>). The size of the FM torus is completely determined by inner most radius of the torus (r<sub>in</sub>) and r<sub>max</sub>. The angular momentum mass density determines the specific enthalpy of the fluid _h_ (cf. Equation [3.6](https://doi.org/10.1086/154565)). The remaining fluid variables are computed from _h_ using the ideal gas EOS and the isentropic condition. The region outside the torus is initialized to zero enthalpy and density and internal energy are set to their respective flood values.

To maintain a purely azimuthal flow, u<sup>r</sup> = u<sup>θ</sup> = 0. Equation [3.3](https://doi.org/10.1086/154565) followed by appropriate coordinate transformations yields u<sup>φ</sup>. u<sup>t</sup> is finally determined from the normalization condition, ![equation](https://latex.codecogs.com/svg.image?u%5E%7B%5Cmu%7Du_%7B%5Cmu%7D%20=%20-1).

## Adding the M in MHD (magnetic field variables)

There is dichotomy in accretion flows based on the magnetic flux threading the event horizon: SANE (Standard and Normal Evolution) (cf. [this](https://academic.oup.com/mnras/article/436/4/3856/989398)) and MAD (Magnetically Arrested Disks) (cf. [this paper](https://academic.oup.com/pasj/article/55/6/L69/2055460)).