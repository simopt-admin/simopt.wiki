## Instructions

### Steps to run one or more solvers on one or more problems:

1. Clone or fork the [simopt](https://github.com/simopt-admin/simopt) repository.

2. Open MATLAB and set the path to the *Experiments* folder.

3. From the MATLAB terminal, run the command

`RunWrapper({'ProblemName1', 'ProblemName2', ...}, {'SolverName1', 'SolverName2', ...}, NumberOfMacroreplications)`

This will run multiple macroreplications of each specified solver on each specified problem. For example, the command

`RunWrapper({'SAN'},{'NELDMD'},10)`

will run 10 macroreplications of the Nelder-Mead solver on the Stochastic Activity Network problem.

4. From the MATLAB terminal, run the command

`PlotWrapper({'ProblemName1', 'ProblemName2', ...}, {'SolverName1', 'SolverName2', ...}, NumberOfPostReplications)`

This will read in the data produced by the previous run of `RunWrapper.m`, take replications in a post-processing step, and produce convergence plots with mean performance (95% confidence intervals) and median performance (0.25-0.75 quantiles). For example, the command

`PlotWrapper({'SAN'},{'NELDMD'},50)`

will produce convergence plots of the Nelder-Mead solver on the Stochastic Activity Network based on 50 post-replications taken at each reported solution.