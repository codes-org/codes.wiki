# **The CODES Project**

Discrete event driven simulation of HPC system architectures and subsystems has emerged as a productive and cost-effective means to evaluating potential HPC designs, along with capabilities for executing simulations of extreme scale systems. The goal of the CODES project is use highly parallel simulation to explore the design of exascale storage/network architectures and distributed data-intensive science facilities.

Our simulations build upon the Rensselaer Optimistic Simulation System (ROSS), a discrete event simulation framework that allows simulations to be run in parallel, decreasing the simulation run time of massive simulations to hours. We are using ROSS to explore topics including large-scale storage systems, I/O workloads, HPC network fabrics, distributed science systems, and data-intensive computation environments.

Historically, the CODES project has been a collaboration between the Mathematics and Computer Science department at Argonne National Laboratory and Rensselaer Polytechnic Institute. We have collaborated with researchers at University of California at Davis to come up with novel methods for analysis and visualizations of large-scale event driven simulations. We have also collaborated with Lawrence Livermore National Laboratory for modeling HPC interconnect systems.

## Quick startup

Check [install and experiments scripts](install-and-experiments-CODES-v1.5.0) for a quick guide on how to compile and run some experiments in CODES v1.5.0.

## Tutorials and Introductions

* [PDES and ROSS: Starting from Scratch](tutorial-pdes-ross)
* [CODES Overivew](tutorial-codes-overview)
* [Installing CODES](tutorial-installation)
* [Synthetic Workload Development](tutorial-codes-synthetic-workload-development)
* [CODES Inner Workings: How does CODES actually work?](tutorial-codes-interactions)
* [CODES Development Ideology](codes-development-ideology)
* [Execution Example: 1D Dragonfly](codes-example-dragonfly-dally)

## Contributing To CODES

* [Creating a Contribution](Create-a-Contribution)

## Links

Some of the links below might contain woefully outdated info. They are kept for completeness reasons: CODES is (or was once) capable of all things mentioned below; the precise instructions to run some of the mentioned capabilities are different now than what they were when the instructions were written.

* [Optimistic Performance Tuning Tips](Optimistic-Performance-Tuning-Tips)
* [Workload generator](codes-workloads)
  * [I/O workloads](codes-io-workloads)
  * [Synthetic network workloads](codes-synthetic-replay)
  * [DUMPI application traces](codes-dumpi-workload)
  * [Translating collectives via Cortex](codes-cortex-workload)
  * [Installing and running codes online simulation with Union](installing-and-running-codes-online-simulation-with-Union)
* [CODES network modeling](codes-networks)
  * [Multi-rail fat tree network model](codes-fattree)
  * [Dragonfly network model (Legacy Dally style)](codes-dragonfly-old)
  * [Dragonfly network model (Cray style)](codes-dragonfly)
  * [Torus network model](codes-torus)
  * [Slim fly network model](codes-slimfly)
  * [LogGP network model](codes-loggp)
  * [Simple-net/SimpleP2P network model](codes-simplenet)
  * [Dragonfly Plus Network Model](Dragonfly-Plus)
* [CODES/ROSS LP Configuration](codes-configuration)
* [Quality of Service quick-start](Quality-of-Service)
* Installing on other architectures
    * [Installing CODES on CCI's AiMOS Power9 Supercomputer](Installing-CODES-on-CCI's-AiMOS-Power9-Supercomputer)
* [Using ROSS Instrumentation with CODES](Using-ROSS-Instrumentation-with-CODES)
* [Storage/utility models](codes-storage-models)
* [Implementation details for Network Surrogate - Packet latency prediction](packet-latency-surrogate-director-api)
