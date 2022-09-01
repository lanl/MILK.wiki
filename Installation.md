MILK requires the current MAUD experimental build due to feature development and java support. Only OSX is currently compiled by Luca. Python requirements are packaged in the conda environement.yml.

To install:
1. install anaconda or miniconda
2. Clone the MILK repository locally
3. To install MILK locally in terminal navigate to the repository and run
```bash
conda env create -f environment.yml
```
By editing environment.yml, the name of the conda environment can be changed from the default "milk" to e.g. "milk_test" or so.

4. To install your MAUD path to your conda environment run
```bash
config_maud.py -p /path/to/maud/application/Maud.app
```
MILK uses the bash key $MAUD_PATH if it is defined unless a path is specified in the milk.json file.