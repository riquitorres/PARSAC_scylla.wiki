Installation and running of PARSAC in Scylla

ssh -X scylla 

* Download and install parsac 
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
```
Clone ERSEM in Scylla
```bash
# ADD ssh_key to github for scylla 
git clone git@github.com:pmlmodelling/ersem-dev.git ERSEM
cd ERSEM
git co lake_erie
```
Compile GOTM-ERSEM
```
cd ~/Code/build


