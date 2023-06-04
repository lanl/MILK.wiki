MILK requires MAUD versions greater than 2.995.
Python requirements are packaged in the conda environement.yml.

To install:
1. install anaconda or miniconda
2. Clone the MILK repository locally.

```bash
git clone https://github.com/lanl/MILK.git
```

If you don't use git, you might need to configure proxy settings. The command line git must work before going on to step 3.
```
git config --global http.proxy http://yourproxy:port#### 
```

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

If you want to pull the latest from the master branch, then on the command line navigate to the clone MILK directory and type

```bash
git pull
```

If there are local changes and you don't want to keep them, then on the command line type 

```bash
git fetch
git reset --hard HEAD
git pull
```

If the bin files have been modified, you will need to reinstall them in the MILK conda env
```
python -m pip install -e .\
```

# Things about Maud

Most Maud settings are saved in ~/Documents/Maud after Maud is opened for the first time. But Maud preferences are saved as Java preferences that are in different folders depending on the operating system.