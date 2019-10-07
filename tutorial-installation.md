# Tutorial: CODES Installation

## Dependencies
1. Autoconf --version >=2.67
2. Automake --version >= 1.16
3. Bison (3.4 tested)
4. Flex  (2.5.35 tested)
5. pkg-config (0.29.2 tested)
6. MPI (Currently preferring OpenMPI 4.0)
7. ROSS*

### *ROSS
CODES master branch is designed to always be up to date with the latest master branch of ROSS - but this isn't a perfect system and CODES/ROSS release pairs are recommended unless you need the latest CODES version. Each CODES release will have a specific recommended ROSS version that is tested to work in the description of said release.

#### Installing ROSS
Detailed installation can be found here: https://ross-org.github.io/setup/installation.html

We recommend that you have some parent directory structure of some kind that holds all of the source and installation directories for things like ROSS and CODES. Let's assume that that directory is: `~/codes-dev/`

A quick and dirty out-of-tree ROSS installation is found below:
```
    cd ~/codes-dev
    git clone http://github.com/ross-org/ROSS.git
    mkdir build-ross
    cd build-ross

    cmake -DCMAKE_INSTALL_PREFIX:path=`pwd` -DCMAKE_C_COMPILER=$(which mpicc) -DCMAKE_CXX_COMPILER=$(which mpicxx) ../ROSS

    make install
```
This will install ROSS into `~/codes-dev/build-ross/` and its CODES-required libraries in `~/codes-dev/build-ross/lib/`.

If you already have a version of ROSS installed it is important that you execute `git pull` from the `master` branch and rebuild from that (or from the specific Git SHA from the CODES release you are using via `git checkout <SHA>`)

## Installing CODES