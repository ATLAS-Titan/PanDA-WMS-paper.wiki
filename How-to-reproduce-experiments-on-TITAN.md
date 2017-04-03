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

`git clone https://github.com/AA919/Experiments-ATLAS-paper`

## Copy input file on Lustre shared filesystem

AthenaMP requires some input files. This files can be download at the following link: 

http://jmp.sh/vOBrUy1

They must be copied in a folder that is accessible from Titan's worker nodes. Usually this is possible in the personal project area that ORNL makes available on Lustre.
The archive must be decompressed
```bash
 tar -xf files.tar
```
We suggest to copy the files by following a procedure similar to:
```bash
cp -r filePandaExp /lustre/atlas2/csc108/scratch/aleang9/filePandaExp
``` 
where '/lustre/atlas2/csc108/scratch/aleang9/' is substituted with the personal user area.

Once the files have been copied, the entry 'PathFiles' in run.json must be changed accordingly.

## Setting the personal project on TITAN. 

1. Open config.json
2. Modify the entry 'project' with the name of a project that you are allowed to use on Titan

**Launch the experiment**

## Run the example (with the virtualenv active)

python dispatcher.py <# Titan's nodes> < # AthenaMP > < walltime> < simulation file >

where < simulation file > can be 'etc/input_16' for a simulation of 16 events or 'etc/input_100' for a simulation of 100 events.
 
## Output and processing data

The output consists in sandbox that will contain all the logs of the execution and the output files of AthenaMP. The sandbox will be written in the path specified in 'PathFiles'.

Once sandboxes have been collected, they can be put inside a folder and the same data used for the experiments can be extracted by using the instructions in \[Extract data](https://github.com/ATLAS-Titan/PanDA-WMS-paper/wiki/How-to-extract-data-from-the-sandbox)










