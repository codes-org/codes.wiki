# Quick Start for Running HPC Interconnect Simulations

## Installation:

1- Install CODES, ROSS and DUMPI using the installation instructions available at:

https://xgitlab.cels.anl.gov/codes/codes/wikis/installation

2- Download and untar the AMG 216 ranks, Multigrid 125 ranks and Crystal Router 100 ranks trace using the following:

wget https://portal.nersc.gov/project/CAL/doe-miniapps-mpi-traces/AMG/df_AMG_n216_dumpi.tar.gz


wget https://portal.nersc.gov/project/CAL/doe-miniapps-mpi-traces/MultiGrid_C/MultiGrid_C_n125_dumpi.tar.gz


wget https://portal.nersc.gov/project/CAL/doe-miniapps-mpi-traces/CrystalRouter/100.tar.gz


The AMG and Crystal router traces use point to point operations. Multigrid uses both point to point and collective operations.

## Exercise 1 

### Running single job with point to point communication

## Exercise 2

### Running single job with collective communication

## Exercise 3

### Running multiple jobs with contiguous allocation

## Exercise 4 

### Running multiple jobs with random job allocation