# How to set Radical Pilot on ORNL's TITAN

## Setting of Environment Variables
`export LD_PRELOAD=/lib64/librt.so.1`
### MongoDB URL 
`export RADICAL_PILOT_DBURL=mongodb://144.76.72.175/alessio`

**Please note that this database url is available for small tests. Use your own database for large experimental campaigns**


## Module Loading for the creation of the virtualenv
`module load python`

`module load python_setuptools`

`module load python_virtualenv`

`module load python_pip`

## Download from git hub

`git clone https://github.com/radical-cybertools/radical.pilot` **branch:** `titan`

`git clone https://github.com/radical-cybertools/radical.utils` **branch:** `titan`

`git clone https://github.com/radical-cybertools/saga-python` **branch:** `titan`



## Creation of the virtualenv

`virtualenv <name>`


## Activate the virtualenv

`source <name>/bin/activate`

## Installation of all the requirements in the virtualenv (Assuming radical-utils, saga-python and radical-pilot in the same directory)

`pip install radical-utils/ saga-python/ radical-pilot/`

## Download of the code

`git clone https://github.com/ATLAS-Titan/misc/`



**Launch the experiment**

## Run the example (with the virtualenv active)

python dispatcher.py <# Titan's nodes> <# AthenaMP> <walltime> <simulation file>









