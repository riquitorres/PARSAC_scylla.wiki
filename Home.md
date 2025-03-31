Installation and running of PARSAC in Scylla

ssh -X scylla 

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

```bash
cd ~/Code/build
cmake  ../gotm -DFABM_BASE=../FABM    -DFABM_ERSEM_BASE=~/Code/ERSEM/  -DCMAKE_INSTALL_PREFIX=~/Code/local/  -DFABM_EMBED_VERSION=True -DFABM_INSTITUTES="ersem;bb" -DCMAKE_BUILD_TYPE=debug -DNetCDF_INCLUDE_DIRS=/scyllapfs/sw/libs/netcdf-hdf5parallel/4.9.2/oneapi-2024.1/include/
# still misses -lm 
```


