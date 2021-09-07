# Quasilinear formulation of PDEs and hyperbolicity

A wide variety of PDEs have the form,

![equation](https://latex.codecogs.com/svg.image?%5Cpartial_%7Bt%7D%5Cboldsymbol%7BU%7D%20&plus;%20%5Cboldsymbol%7BA%7D(%5Cboldsymbol%7BU%7D)%5Ccdot%5Cboldsymbol%7B%5Cnabla%7D%5Cboldsymbol%7BU%7D%20=%200),

where **U** is the set of variables we are interested in. This is known as the _quasilinear formulation_ of PDEs. The governing equations of GRMHD can also be cast in a similar form (cf. [Anile 1990](https://www.cambridge.org/core/books/relativistic-fluids-and-magnetofluids/9DE161DF58806E06B4819E250790E314)). Note that **A(U)** is an ![equation](https://latex.codecogs.com/svg.image?n%5Ctimes%20n) matrix that consists of functions of **U** where _n_ is the length of **U**. We say that a PDE is _hyperbolic_ if **A** is diagonalizable and has real entries (which are its eigenvalues, ![equation](https://latex.codecogs.com/svg.image?a_1,%20a_2,%20a_3,%20...%20,a_n)). Of course this also means it has _n_ eigenvectors corresponding to those eigenvalues and these are important as they physically mean something but we'll get to that in a moment.