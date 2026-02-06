The Stationary study is used when field variables do not change over time.

Examples: In electromagnetics, it is used to compute static electric or magnetic fields, as well as direct currents. In heat transfer, it is used to compute the temperature field at thermal equilibrium. In solid mechanics, it is used to compute deformations, stresses, and strains at static equilibrium. In fluid flow it is used to compute the steady flow and pressure fields. In chemical species transport, it is used to compute steady-state chemical composition in steady flows. In chemical reactions, it is used to compute the chemical composition at equilibrium of a reacting system.

It is also possible to compute several solutions, such as a number of load cases, or to track the nonlinear response to a slowly varying load.

The Time Dependent study is used when field variables change over time.

Examples: In electromagnetics, it is used to compute transient electromagnetic fields, including electromagnetic wave propagation in the time domain. In heat transfer, it is used to compute temperature changes over time. In solid mechanics, it is used to compute the time-varying deformation and motion of solids subject to transient loads. In acoustics, it is used to compute the time-varying propagation of pressure waves. In fluid flow, it is used to compute unsteady flow and pressure fields. In chemical species transport, it is used to compute chemical composition over time. In chemical reactions, it is used to compute the reaction kinetics and the chemical composition of a reacting system.



The Semiconductor Equilibrium study step assumes that the charge carriers are in thermal equilibrium, so it only solves Poisson's equation (while still taking into account the space charge density from the charge carriers and the ionized dopants). This provides the most efficient solution for systems known to be in equilibrium, as well as an option to generate the initial condition for solving nonequilibrium models.


This initialization study is used to adaptively refine the mesh based upon the gradient of the impurity doping concentration.


The Small-Signal Analysis, Frequency Domain study is used for studying small oscillations about a biased solution in electromagnetics. The study consists of two study steps: a Stationary study step, for computing the biased solution, followed by a Frequency Domain, Perturbation study step, for computing the frequency response about the biased solution. For the second study step, the computation is for a linear perturbation about the biased solution.

