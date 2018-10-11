# Installing Conceptual with CODES

This page describes the step-by-step process to compile Conceptual and its dependencies and enable online simulation with CODES. First, create a directory in which all these dependencies will be installed. In the following, we will assume this directory is $HOME/CODES.

### Installing Conceptual (mandatory)

Download Conceptual at https://ccsweb.lanl.gov/~pakin/software/conceptual/download.html (version 1.5.1 or greater)

```bash
cd $HOME/CODES
tar xvf conceptual-1.5.1.tar.gz
mv conceptual-1.5.1 conceptual
cd conceptual
./configure --prefix=$HOME/CODES/install/conceptual
make
make install
cd ../
```


### Installing Boost-Python (mandatory)

Download boost at http://www.boost.org/users/download/ (version 1.68 or greater)

```bash
tar xvf boost_1_68_0.tar.gz
mv boost_1_68_0 boost
cd boost
./bootstrap.sh --prefix=$HOME/CODES/install/boost  --with-libraries=python
./b2 install
cd ../
```

###  Installing Argobots (mandatory)

```bash
git clone --origin argobots git@github.com:pmodels/argobots.git argobots
cd argobots
./autogen.sh
mkdir build
cd build
make -j 
make -j install
cd ../
```

### Installing ROSS

```bash
git clone https://github.com/carothersc/ROSS.git
mv ROSS ross
cd ross
mkdir build
cd build
ARCH=x86_64 CC=mpicc CXX=mpicxx cmake .. -G "Unix Makefiles" -DCMAKE_INSTALL_PREFIX=$HOME/CODES/install/ross
make
make install
cd ../..
```

### Installing CODES

Create a directory in which all the configurations of the online workload will be stored. In the following, we will assume this directory is $HOME/CODES/configrootdir.

```bash
mkdir $HOME/CODES/configrootdir
git clone https://xgitlab.cels.anl.gov/codes/codes.git
cd codes
./prepare.sh
mkdir build
cd build
../configure --prefix=$HOME/CODES/install/codes CC=mpicc CXX=mpicxx CFLAGS='-g -O0' CXXFLAGS='-g -O0' \
        PKG_CONFIG_PATH=$HOME/CODES/install/ross/lib/pkgconfig:$HOME/CODES/install/argobots/lib/pkgconfig \
        --with-boost=$HOME/CODES/install/boost \
        --with-conceptual=$HOME/CODES/install/conceptual \
        --with-online=$HOME/CODES/configrootdir
make
make install
cd ../..
```

# Running online simulations with CODES and Conceptual


### Prepare the online workload

Create a directory in which all the online workload files will be stored. In the following, we will assume this directory is $HOME/CODES/codes/scripts/conceptual_benchmarks.

* We created a python script to translate the conceptual language files under directory $HOME/CODES/codes/scripts/conceptual_benchmarks into skeleton MPI programs. For example,


```bash
cd $HOME/CODES/codes/scripts/conceptual_benchmarks
python ./translate_conc_src.py ./ $HOME/CODES/codes $HOME/CODES/install/conceptual/bin/ncptl
```

### Recompile CODES

```bash
cd $HOME/CODES/codes/build
make
make install
cd ../..
```

### Create Conceptual Configuration File
In $HOME/CODES/configrootdir, a JSON file named conceptual.json should be created to specify the parameters of the Conceptual benchmarks.

```bash
cat $HOME/CODES/configrootdir/conceptual.json
{
  "latency": {
    "argc": 5,
    "argv": [
      "latency",
      "-r",
      "10000",
      "-m",
      "1K"
    ]
  }
}
```

### Running simulations

* Running the simulation in sequential mode 

```bash
$HOME/CODES/install/codes/bin/model-net-mpi-replay --sync=1 --num_net_traces=2 
	--workload_name=conceptual-latency  --workload_type=conc-online 
	-- $HOME/CODES/codes/src/network-workloads/conf/modelnet-mpi-test.conf
```

* Running the simulation in optimistic mode 

```bash
mpirun -np 2 $HOME/CODES/install/codes/bin/model-net-mpi-replay --sync=3 --num_net_traces=2 
	--workload_name=conceptual-latency  --workload_type=conc-online 
	-- $HOME/CODES/codes/src/network-workloads/conf/modelnet-mpi-test.conf
```

* Run the simulation with multiple job allocations

```bash
$HOME/CODES/install/codes/bin/model-net-mpi-replay --sync=1
	--workload_conf_file=$HOME/CODES/codes/src/network-workloads/conf/online-workloads.conf
	--alloc_file=$HOME/CODES/codes/src/network-workloads/conf/online-allocation-rand.conf
	--workload_type=conc-online 
	-- $HOME/CODES/codes/src/network-workloads/conf/modelnet-mpi-test.conf
```

* To run in optimistic mode

```bash
mpirun -np 4 $HOME/CODES/install/codes/bin/model-net-mpi-replay --sync=3
	--workload_conf_file=$HOME/CODES/codes/src/network-workloads/conf/online-workloads.conf
	--alloc_file=$HOME/CODES/codes/src/network-workloads/conf/online-allocation-rand.conf
	--workload_type=conc-online 
	-- $HOME/CODES/codes/src/network-workloads/conf/modelnet-mpi-test.conf
```