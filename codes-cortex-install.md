# Installing CODES with Cortex

This page describes the step-by-step process to compile CODES and its dependencies and enable Cortex. First, create a directory in which all these dependencies will be installed. In the following, we will assume this directory is $HOME/CODES.

## Installing DUMPI (mandatory)

```bash
        git clone https://github.com/sstsimulator/sst-dumpi.git
        mv sst-dumpi dumpi
        cd dumpi
        ./bootstrap.sh
        mkdir build
        cd build
        ../configure --disable-libdumpi --enable-libundumpi --prefix=$HOME/CODES/install/dumpi
        make
        make install
        cd ../..
```