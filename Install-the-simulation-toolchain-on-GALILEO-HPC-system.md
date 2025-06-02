Here are the commands to install the neurodamus toolchain on GALILEO
```bash
module purge
module load gcc/12.2.0
module load intel/oneapi-2022--binary intelmpi/oneapi-2022--binary
module load python/3.11.7--gcc--10.2.0
module load hdf5/1.10.7--intel-oneapi-mpi--2021.4.0--intel--2021.4.0
module load cmake ninja
module swap gcc/12.2.0 gcc/10.2.0

python -m venv venv
. ./venv/bin/activate
python -m pip install --upgrade pip setuptools
pip install cython numpy wheel pkgconfig

# install libsonata
CC=mpicc CXX=mpicxx pip install git+https://github.com/openbraininstitute/libsonata

# install libsonata report
git clone  https://github.com/openbraininstitute/libsonatareport.git --recursive --depth=1
cd libsonatareport/
mkdir build && cd build
cmake -DCMAKE_INSTALL_PREFIX=$(pwd)/install -DCMAKE_BUILD_TYPE=Release -DSONATA_REPORT_ENABLE_SUBMODULES=ON -DSONATA_REPORT_ENABLE_MPI=ON ..
cmake --build . --parallel
cmake --build . --target install
cd ..
cd ..
export SONATAREPORT_DIR=$(pwd)/libsonatareport/build/install

# install neuron with reporting enabled
git clone https://github.com/neuronsimulator/nrn.git
python -m pip install --upgrade pip -r nrn/nrn_requirements.txt
cmake -B nrn/build -S nrn -G Ninja \
  -DPYTHON_EXECUTABLE=$(which python) \
  -DCMAKE_INSTALL_PREFIX=$(pwd)/nrn/build/install \
  -DNRN_ENABLE_MPI=ON \
  -DNRN_ENABLE_INTERVIEWS=OFF \
  -DNRN_ENABLE_CORENEURON=ON \
  -DCMAKE_C_COMPILER=mpicc \
  -DCMAKE_CXX_COMPILER=mpicxx \
  -DCORENRN_ENABLE_REPORTING=ON \
  -DCMAKE_PREFIX_PATH=$SONATAREPORT_DIR
cmake --build nrn/build --parallel
cmake --build nrn/build --target install

# build h5py with the local hdf5 library
CC="mpicc" HDF5_MPI="ON" HDF5_INCLUDEDIR=${HDF5_HOME}/include HDF5_LIBDIR=${HDF5_HOME}/lib pip install --no-cache-dir --no-binary=h5py h5py --no-build-isolation

# install neurodamus
git clone https://github.com/openbraininstitute/neurodamus.git  && cd neurodamus  && pip install .
cd ..

# build models 	  
export PYTHONPATH=$(pwd)/nrn/build/install/lib/python:$PYTHONPATH
export SONATAREPORT_DIR=$(pwd)/libsonatareport/build/install
export PATH=$(pwd)/nrn/build/install/bin:$PATH
git clone  https://github.com/openbraininstitute/neurodamus-models.git
DATADIR=$(python -c "import neurodamus; from pathlib import Path; print(Path(neurodamus.__file__).parent / 'data')")
export NMODL_PYLIB=/cineca/prod/opt/compilers/python/3.11.7/gcc--10.2.0/lib/libpython3.so
export NMODLHOME=$(pwd)/nrn/build/install/
cmake -B neurodamus-models/build -S neurodamus-models/           -DCMAKE_INSTALL_PREFIX=$PWD/neurodamus-models/install           -DCMAKE_INSTALL_RPATH_USE_LINK_PATH=ON           -DCMAKE_PREFIX_PATH=$SONATAREPORT_DIR           -DNEURODAMUS_CORE_DIR=${DATADIR}           -DNEURODAMUS_MECHANISMS=hippocampus           -DNEURODAMUS_NCX_V5=ON
VERBOSE=1 CXX=mpiicpc cmake --build neurodamus-models/build
cmake --install neurodamus-models/build
./neurodamus-models/install/bin/special -python
```

After the installation, users could use this script to submit a simulation job on GALILEO
```bash
#!/bin/bash -l
#SBATCH --job-name="sim_bbp_rat"
#SBATCH --output=rat-out-bbp-%j.log
#SBATCH --error=rat-err-bbp-%j.log
#SBATCH --partition=g100_usr_prod
#SBATCH --nodes=10
#SBATCH --exclusive
#SBATCH --ntasks-per-node=48
#SBATCH --time=01:00:00
#SBATCH --account=EIRI_E_LSNMIF

##SBATCH --mail-user
##SBATCH --mail-type=ALL


module purge
module load gcc/12.2.0
module load intel/oneapi-2022--binary intelmpi/oneapi-2022--binary
module load python/3.11.7--gcc--10.2.0
module load hdf5/1.10.7--intel-oneapi-mpi--2021.4.0--intel--2021.4.0
module load cmake ninja
module swap gcc/12.2.0 gcc/10.2.0

INSTALL_HOME=/g100_work/EIRI_E_LSNMIF/hippocampus2
. ${INSTALL_HOME}/venv/bin/activate 

export PYTHONPATH=$INSTALL_HOME/nrn/build/install/lib/python:$PYTHONPATH
export PATH=$INSTALL_HOME/nrn/build/install/bin:$PATH

export NEURODAMUS_HIPPOCAMPUS_ROOT=$INSTALL_HOME/neurodamus-models/install
export HOC_LIBRARY_PATH=$NEURODAMUS_HIPPOCAMPUS_ROOT/share/neurodamus_hippocampus/hoc
export PATH=$NEURODAMUS_HIPPOCAMPUS_ROOT/bin:$PATH

NEURODAMUS_PYTHON=$(python -c "import neurodamus; from pathlib import Path; print(Path(neurodamus.__file__).parent / 'data')")

srun special -mpi -python $NEURODAMUS_PYTHON/init.py --configFile=simulation_config.json
```
