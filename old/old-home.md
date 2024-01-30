# **The CODES Project**

Discrete event driven simulation of HPC system architectures and subsystems has emerged as a productive and cost-effective means to evaluating potential HPC designs, along with capabilities for executing simulations of extreme scale systems. The goal of the CODES project is use highly parallel simulation to explore the design of exascale storage/network architectures and distributed data-intensive science facilities. 

Our simulations build upon the Rensselaer Optimistic Simulation System (ROSS), a discrete event simulation framework that allows simulations to be run in parallel, decreasing the simulation run time of massive simulations to hours. We are using ROSS to explore topics including large-scale storage systems, I/O workloads, HPC network fabrics, distributed science systems, and data-intensive computation environments.

Historically, the CODES project has been a collaboration between the Mathematics and Computer Science department at Argonne National Laboratory and Rensselaer Polytechnic Institute. We have collaborated with researchers at University of California at Davis to come up with novel methods for analysis and visualizations of large-scale event driven simulations. We have also collaborated with Lawrence Livermore National Laboratory for modeling HPC interconnect systems.

## Tutorials and Introductions:

* [PDES and ROSS: Starting from Scratch](tutorial-pdes-ross)
* [CODES Overivew](tutorial-codes-overview)
* [Installing CODES](tutorial-installation)
* [Synthetic Workload Development](tutorial-codes-synthetic-workload-development)
* [CODES Inner Workings: How does CODES actually work?](tutorial-codes-interactions)
* [CODES Development Ideology](codes-development-ideology)
* [Execution Example: 1D Dragonfly](codes-example-dragonfly-dally)

## Contributing To CODES:
* [Creating a Contribution](Create-a-Contribution)
* [Join our Mailing List](https://mailchi.mp/75d0c8aa42c3/codes-user-group)

## Links
* [Installation Guide](installation)

* [CODES/ROSS resources](getting-started)

* [Best practices for developing CODES models](codes-best-practices)

* [Optimistic Performance Tuning Tips](Optimistic-Performance-Tuning-Tips)

* [Workload generator](codes-workloads)
  * [I/O workloads](codes-io-workloads)
  *  [Synthetic network workloads](codes-synthetic-replay)
  * [DUMPI application traces](codes-dumpi-workload)
  * [CoNCePTuaL Domain Specific Language](installing-and-running-codes-online-simulation-with-conceptual)

* [Translating collectives via Cortex](codes-cortex-workload)

* [CODES network modeling](codes-networks)
   * [Multi-rail fat tree network model](codes-fattree)
   * [Dragonfly network model(Legacy Dally style)](codes-dragonfly-old)
   * [Dragonfly network model(Cray style)](codes-dragonfly)
   * [Torus network model](codes-torus)
  * [Slim fly network model](codes-slimfly)
  * [LogGP network model](codes-loggp)
   * [Simple-net/SimpleP2P network model](codes-simplenet)
  * [Dragonfly Plus Network Model](dragonfly-plus)

* [Storage/utility models](codes-storage-models)

* [Generating job allocations](codes-allocations)

* [CODES/ROSS LP Configuration](codes-configuration)

* [Quick Start Interconnect](quick-start-interconnects)

* [Building on Theta](build-on-theta)

* [Known Issues](known-issues)

* [Using ROSS Instrumentation with CODES](Using-ROSS-Instrumentation-with-CODES)

* [Quality of Service quick-start](Quality-of-Service)

* [TODO: Add details on tracking memory consumption ]    