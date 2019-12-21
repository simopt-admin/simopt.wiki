## Instructions

### Steps to run one or more solvers on one or more problems:

**1.** Clone or fork the [simopt](https://github.com/simopt-admin/simopt) repository.

**2.** Open MATLAB and set the path to the [*Experiments*](https://github.com/simopt-admin/simopt/tree/master/Experiments) folder.

**3.** From the MATLAB terminal, run the command

`RunWrapper({'ProblemName1', 'ProblemName2', ...}, {'SolverName1', 'SolverName2', ...}, NumberOfMacroreplications)`

This will run multiple macroreplications of each specified solver on each specified problem. The outputs from each solver-problem pair will be saved in a MATLAB workspace (.mat) file in the [RawData](https://github.com/simopt-admin/simopt/tree/master/Experiments/RawData) folder.

For example, the command `RunWrapper({'SAN'},{'NELDMD'},10)` will run 10 macroreplications of the [Nelder-Mead](https://github.com/simopt-admin/simopt/tree/master/Solvers/NELDMD) solver on the [Stochastic Activity Network](https://github.com/simopt-admin/simopt/tree/master/Problems/SAN) problem.
The outputs will be stored in a file named `RawData_NELDMD_on_SAN.mat`.

**4.** From the MATLAB terminal, run the command

`PostWrapper({'ProblemName1', 'ProblemName2', ...}, {'SolverName1', 'SolverName2', ...}, NumberOfPostReplications)`

This will read in the data produced by the previous run of `RunWrapper.m` and take fresh replications in a post-processing step. The outputs from each solver-problem pair will be saved in a MATLAB workspace (.mat) file in the [PostData](https://github.com/simopt-admin/simopt/tree/master/Experiments/PostData) folder.

For example, the command `PostWrapper({'SAN'},{'NELDMD'},50)` will take 50 post-replications at each reported solution from the macroreplications of the Nelder-Mead solver on the Stochastic Activity Network. The outputs will be stored in a file named `PostData_NELDMD_on_SAN.mat`.

**5.** From the MATLAB terminal, run the command

`PlotWrapper({'ProblemName1', 'ProblemName2', ...}, {'SolverName1', 'SolverName2', ...})`

This will read in the data produce by the previous run of `PostWrapper.m' and produce convergence plots with mean performance (95% confidence intervals) and median performance (0.25-0.75 quantiles). The plots for each problem will be saved in MATLAB figure (.fig) files in the [Plots](https://github.com/simopt-admin/simopt/tree/master/Experiments/Plots) folder.

For example, the command `PlotWrapper({'SAN'},{'NELDMD'})` will produce convergence plots of the Nelder-Mead solver on the Stochastic Activity Network based on data stored in `PostData_NELDMD_on_SAN.mat`. The two plots produced will be saved as `SAN_MeanCI.fig` and `SAN_Quantile.fig`.