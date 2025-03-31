Installation and running of PARSAC in Scylla

ssh -X scylla 

Make sure your conda environment are located in /work/users/
This required installing parsac in a new prefix 
```conda env create -f environment.yaml --prefix /work/rito/.conda/envs/```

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
```
conda install netcdf-fortran
conda install gfortran
```

```bash
cd ~/Code/build
export CSS=/scyllapfs/hpe/fthomas/css
module use /scyllapfs/hpe/fthomas/css/modules/modulefiles/
module load netcdf-hdf5parallel/gnu/impi-ofi/4.9.0
cmake  ../gotm -DFABM_BASE=../FABM    -DFABM_ERSEM_BASE=~/Code/ERSEM/  -DCMAKE_INSTALL_PREFIX=~/Code/local/

#cmake  ../gotm -DFABM_BASE=../FABM    -DFABM_ERSEM_BASE=~/Code/ERSEM/  -DCMAKE_INSTALL_PREFIX=~/Code/local/  -DFABM_EMBED_VERSION=True -DFABM_INSTITUTES="ersem;bb" -DCMAKE_BUILD_TYPE=debug -DNetCDF_INCLUDE_DIRS=/scyllapfs/sw/libs/netcdf-hdf5parallel/4.9.2/oneapi-2024.1/include/
# still misses -lm 
```
To finish install mpi4py in parsac conda environment


