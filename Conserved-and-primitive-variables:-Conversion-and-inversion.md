## Conserved and primitive variables

Conserved variables were discussed in [this section](https://github.com/vedantdhruv96/iharm2d_v4/wiki/Formulations-of-hyperbolic-PDEs-and-Godunov's-scheme#conservative-formulation). For the GRMHD equations the conserved variables vector is,

![equation](https://latex.codecogs.com/svg.image?%5Cboldsymbol%7BU%7D%5Cequiv%5Csqrt%7B-g%7D(%5Crho%20u%5Et,%20T%5Et_t,%20T%5Et_i,%20B%5Ei)).

In addition to these, fluid codes define an additional vector of variables, _primitives_ (**P**). These variables have the advantage,

* Facilitate computing the interface states via reconstruction and consequently the fluxes. 
* Facilitate computing the fluid source terms (since it involves computing the components of the stress-energy tensor)
* Can be physically better understood.

The primitive variables vector is,

![equation](https://latex.codecogs.com/svg.image?%5Cboldsymbol%7BP%7D%5Cequiv(%5Crho,%20u,%20%5Ctilde%7Bu%7D%5Ei,%20B%5Ei)).





