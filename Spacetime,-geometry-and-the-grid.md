# Kerr Spacetime

The most natural background to simulate accretion flows around rotating black holes is the Kerr spacetime. The Kerr metric is the vacuum solution to Einstein's field equations around an uncharged, axially-symmetric black hole. The line element for the Kerr metric in the standard Boyer-Lindquist (BL) coordinates (t,r,θ,φ) is,

![equation](https://latex.codecogs.com/svg.image?ds%5E2%20=%20-%5CBig(1-%5Cfrac%7B2M%7D%7B%5CSigma%7D%5CBig)dt%5E2-%5Cfrac%7B4Marsin%5E2%5Ctheta%7D%7B%5CSigma%7Ddtd%5Cphi%20&plus;%20%5Cfrac%7B%5CSigma%7D%7B%5CDelta%5E2%7Ddr%5E2&plus;%5Crho%5E2d%5Ctheta%5E2&plus;%5Cfrac%7BA%7D%7B%5CSigma%7Dsin%5E2%5Ctheta%20d%5Cphi%5E2)

where ![equation](https://latex.codecogs.com/svg.image?%5CSigma=r%5E2&plus;a%5E2cos%5E2%5Ctheta), ![equation](https://latex.codecogs.com/svg.image?%5CDelta=r%5E2-2Mr&plus;a%5E2) and ![equation](https://latex.codecogs.com/svg.image?A=(r%5E2&plus;a%5E2)%5E2-a%5E2%5CDelta%20sin%5E2%5Ctheta). The GRMHD equations are invariant under the mass of the black hole and one often ignores 'M' when discretizing the governing equations. 'a' is the spin of the black hole and can take values, ![equation](https://latex.codecogs.com/svg.image?-1%5Cleq%20a%5Cleq%201).

The Kerr spacetime as expressed in BL coordinates is singular at ∆=0, ie. at r=r<sub>EH</sub> where r<sub>EH</sub> is the event horizon. The Kerr-Schild (KS) coordinates however, are regular at the event horizon and `iharm` discretizes the equation of GRMHD in the KS coordinates, or rather a modified form of KS for computational efficiency. To avoid redundancy, I will not state the details here but redirect the user to [this page](https://github.com/AFD-Illinois/docs/wiki/Coordinates).

# 3+1 decomposition of spacetime

