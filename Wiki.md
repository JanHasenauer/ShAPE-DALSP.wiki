Simulation Algorithm and Parameter Estimation method (ShAPE) for Division-, Age- and Label-Structured Population (DALSP) models.

### Features
The [ShAPE-DALSP](https://github.com/JanHasenauer/ShAPE-DALSP/wiki) software package provides numerical methods for the simulation of division-, age- and label-structured Population models. Furthermore, it facilitates the inference of model parameters from CFSE time-series data. Its key features are
* automatic compilation of symbolically defined DALSP models for the assessment of competing model hypotheses;
* efficient numerical integration by exploiting a decomposition of the solutions;
* multi-start local optimization using forward sensitivity equations for gradient evaluation;
* identifiability and uncertainty analysis using profile likelihoods and Markov chain Monte Carlo methods; and
* parallelization using the MATLAB [Parallel Computing Toolbox](http://www.mathworks.com/products/parallel-computing/) and [Distributed Computing Server](http://www.mathworks.com/products/distriben/).

For the parameter estimation we exploit the Parameter EStimation Toolbox (PESTO) developed in the [Institute of Computational Biology](http://www.helmholtz-muenchen.de/icb) of the [Helmholtz Zentrum München](http://www.helmholtz-muenchen.de).

### Requirements
ShAPE-DALSP is a software package for MATLAB. To exploit its functionality the [Optimization Toolbox](http://www.mathworks.com/products/optimization/) and the [Symbolic Math Toolbox](http://www.mathworks.com/products/symbolic/) are required. For high-performance computing, the [Parallel Computing Toolbox](http://www.mathworks.com/products/parallel-computing/) and [Distributed Computing Server](http://www.mathworks.com/products/distriben/) is required.

### References
If you use this software in a publication, please cite one of the following manuscripts:
* J. Hasenauer, D. Schittler and F. Allgöwer. [Analysis and simulation of division- and label-structured population models: A new tool to analyze proliferation assays](http://link.springer.com/article/10.1007%2Fs11538-012-9774-5). _Bulletin of Mathematical Biology_, 74(11):2692-2732, 2012.
* P. Metzger, J. Hasenauer and F. Allgöwer. Modeling and analysis of division-, age-, and label-structured cell populations. In _Proceedings of 9th International Workshop on Computational Systems Biology_, 55-58, 2012.

### Support or Contact
Jan Hasenauer - jan.hasenauer@helmholtz-muenchen.de
