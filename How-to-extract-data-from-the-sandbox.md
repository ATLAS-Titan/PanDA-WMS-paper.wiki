#  Creation virtualenv and Install of packages
```bash
virtualenv <name virtualenv>
source <name virtualenv>
pip install numpy
git clone https://github.com/radical-cybertools/radical.pilot
cd radical.pilot 
git checkout defffeb
cd ..
git clone https://github.com/radical-cybertools/radical.utils
cd radical.utils 
git checkout e108e90
cd ..
git clone https://github.com/radical-cybertools/radical.analytics
cd radical.analytics 
git checkout 56ecce7
cd ..
git clone https://github.com/radical-cybertools/saga-python
cd saga-python 
git checkout b0cf900
cd ..
pip install radical.utils/ saga-python/ radical.pilot/ radical.analytics
export RADICAL_PILOT_DBURL=mongodb://144.76.72.175/alessio
```

# Launching of the script

python script.py <path of the folder with the experiments>

# Output
A single output file will be generated. The file will be named with the path that is used as argument and will have the extension "csv".




