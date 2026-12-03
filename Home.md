Installation and running of PARSAC in Scylla

ssh -X scylla 

Make sure your conda environment are located in /work/users/
This required installing parsac in a new prefix 
```conda env create -f environment.yaml --prefix /work/rito/.conda/envs/```

* Load appropriate modules for using gnu compiler with GOTM
```
module purge
module load igi/2024.1 netcdf/4.9.2-igi-2024.1
```

* Download and install parsac, GOTM and FABM 
```bash
cd ~/Code/
git co https://github.com/riquitorres/parsac.git
cd parsac
conda env create -f environment.yml
conda activate parsac
pip install .

cd ../
git clone --recursive https://github.com/gotm-model/code.git
cd gotm 
git pull --recurse-submodules

cd ../
git co 
```
Clone ERSEM in Scylla
```bash
# ADD ssh_key to github for scylla 
git clone git@github.com:pmlmodelling/ersem-dev.git ERSEM
cd ERSEM
git co lake_erie
```
Compile GOTM-ERSEM
To use GNU fortran best to install gcc and netcdf in the conda environment otherwise use old modules in Scylla (new ones don't have netcdf gnu)
CORRECTION - using igi toolchain and netcdf works for compiling GOTM

```
conda install netcdf-fortran
conda install gfortran
```

```bash
cd ~/Code/build
cmake  ../gotm -DFABM_BASE=../FABM    -DFABM_ERSEM_BASE=~/Code/ERSEM/  -DCMAKE_INSTALL_PREFIX=~/Code/local/

```
To finish install mpi4py in parsac conda environment
Make sure you are not using a cached mpi4py

```bash
pip cache purge
pip install mpi4py
```
Alternatively (tested December 2026), you can make sure mpi4py is rebuild against Scylla's own MPI as set by module load. Remove mpich and mpi4py if those were already in your parsac conda environment

```bash 
conda list | grep -iE "mpich|mpi4py|^mpi |ucx|libfabric"     # see what conda installed
conda remove --force mpi4py mpich
MPICC=$(which mpicc) pip install --no-binary=mpi4py --no-cache-dir mpi4py
```
Check that mpirun points to Scylla's module 
```bash
which mpicc mpirun     # should point to the module's MPI, not ~/.conda/envs/...
python -c "from mpi4py import MPI; print(MPI.Get_library_version())"
```






