# Installation
Operating system specific installation instructions.
* [Mac](https://github.com/lanl/MILK/wiki/Mac-Installation)
* [Windows](https://github.com/lanl/MILK/wiki/Windows-Installation)
* [Linux](https://github.com/lanl/MILK/wiki/Linux-Installation)

# MILK dependencies
* MILK requires MAUD versions greater than 2.995. The most recent MAUD release is currently (6/3/2023) hosted in the [MAUD Dropbox folder](https://www.dropbox.com/sh/3l4jpjw7mkc3cfo/AAAtzz-9__TMmUdaxlolX68xa?dl=0).
* Python requirements are packaged in the conda environement.yml.

# Using the Docker

It is possible to avoid installing MILK on your system and simply use the Docker container instead. See the main README for details. Note that Docker is currently very slow when used on Windows and Mac with M1 chip due to architecture mismatches and MAUD speed issues.

# Tips and Tricks

Some users have had issues getting conda to solve dependencies quickly. Mamba has been a useful tool when this happens. 

If you have an old anaconda installation might be necessary to [anaconda update](https://docs.anaconda.com/free/anaconda/install/update-version/).

If you are behind proxies you will need to configure on MAC or LINUX:
```
conda config --set proxy_servers.http http://myproxy:port
conda config --set proxy_servers.https https://myproxy:port
git config --global http.proxy http://myproxy:port
python -m pip config set global.proxy http://myproxy:port
```

On Windows you will need to set the HTTP_PROXY and HTTPS_PROXY environment variables.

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

If the bin files have been modified, you will need to reinstall them in the MILK conda bin
```
python -m pip install -e .\
```

# Things about Maud

Most Maud settings are saved in ~/Documents/Maud after Maud is opened for the first time. But Maud preferences are saved as Java preferences that are in different folders depending on the operating system.