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

python script.py \<path of the folder with the experiments\>

# Output
A single output file will be generated. The file will be named with the path that is used as argument and will have the extension "csv".
* Column 1 contains the index of the experiment
* Columns 2,4 and 5 contain the confidence interval of execution time
* Columns 17,19 and 20 contain the confidence interval of the pilot duration
* Columns 12,14 and 15 contain the confidence interval of the overhead 
# Output plotting  

The output file can be plotted by using gnuplot and the script at : [plot script](https://github.com/ATLAS-Titan/PanDA-WMS-paper/blob/master/data/NGE/plot.gnu)
The script must be executed in the same folder of the csv files. All the csv files must be present in the folder. 

