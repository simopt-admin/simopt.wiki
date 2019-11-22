### Welcome to SimOpt!

The purpose of the SimOpt testbed is to encourage development and constructive comparison of simulation-optimization (SO) solvers. We are particularly interested in focusing attention on the finite-time performance of solvers, rather than the asymptotic results that one often finds in related literature.

For the purposes of this site, we define simulation as a very general technique for estimating statistical measures of complex systems. A system is modeled as if the random variables were known. Then values for the variables are drawn randomly from their known probability distributions. Each replication (function evaluation) gives one observation of the system response. By simulating a system in this fashion for multiple replications and recording the responses, one can compute statistics and use them for evaluation and design.

The paper [Pasupathy and Henderson (2006)](https://www.informs-sim.org/wsc06papers/028.pdf) explains the original motivation for the testbed, while the follow-up paper [Pasupathy (2011) and Henderson](https://www.informs-sim.org/wsc11papers/363.pdf) describes an earlier interface for MATLAB implementations of problems and solvers. The paper [Dong et al. (2017)](https://www.informs-sim.org/wsc17papers/includes/files/179.pdf) conducts an experimental comparison of several solvers in SimOpt and analyzes their relative performance. A forthcoming WSC paper (Eckman et al. 2019) describes in detail the recent changes to the architecture of SimOpt and the control of random number streams.

The [Problem Library](https://github.com/simopt-admin/simopt/wiki/Problem-Library) contains a variety of SO test problems. You can also contribute test problems to SimOpt by using pull requests.

The [Solver Library](https://github.com/simopt-admin/simopt/wiki/Solver-Library) provides users with the latest SO solvers to solve different types of SO problems. It is intended to help researchers compare the finite-time performance of existing solvers. Instructions on how to run solvers on problems can be found [here](https://github.com/simopt-admin/simopt/wiki/Instructions).

An earlier website for [SimOpt](http://www.simopt.org) was developed through work supported by the National Science Foundation under Grant Nos. DMI-0400287, CMMI-0800688 and CMMI-1200315. Any opinions, findings and conclusions or recommendations expressed in this material are those of the author(s) and do not necessarily reflect the views of the National Science Foundation (NSF).

