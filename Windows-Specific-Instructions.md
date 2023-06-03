There are two ways of installing the whole package on Windows. One way is to use the Windows Subsystem Linux (WSL) feature, and the other feature is to directly install on Windows.

## Direct install



## WSL

1. We need to first enable WSL. Type "Turn Windows Features on or off" in the start menu. Scroll down and check the box for "Windows Subsystem for Linux.
2. Search for WSL on Windows Store and install Ubuntu-22.04.2.
    * Ubuntu will install then prompt you to create an account. When creating the username, use all lowercases and no special characters like space.
    * Update the Ubuntu system by running `sudo apt update` then `sudo apt upgrade`.
3. Install Anaconda for Linux:
    * Navigate to [Anaconda downloads](https://www.anaconda.com/download#downloads) and find the Anaconda for Linux version for your computer, most likely the 6"4-Bit (x86) Installer". Copy the link address of the file to download.
    * You are most likely in "/home/username/" folder, create a Downloads folder with `mkdir Downloads`
    * Use command `wget [link]` and replace [link] with the link of the Anaconda installer. This will download the installation script to the folder. Pasting in the WSL command line is mouse right click.
    * Use command 'bash Anaconda....sh` to install with the downloaded Anaconda script. Type "Ana" then press "tab" to let the terminal auto-complete the name.
    * When prompted to restart the shell to let the installed Anaconda take effect, simply use command `source ~/.bashrc` to refresh the shell. Now you will see (base) appearing in front of the username and path handle.
4. Install Mambaforge for LInux:
    * Navigate to [MambaForge site](https://github.com/conda-forge/miniforge#mambaforge) and copy the link address for Mambaforge for Linux, then use `wget` then `bash`, and finally `source` like we did with Anaconda.
5. Download MILK, Maud, and Cinema to Workshop folder.
    * The purpose of Mambaforge is to fully install MILK. Before that, let's download these packages. Git is by default installed with Ubuntu.
    * You are still in "Download" folder, navigate to directory above with `cd ..` then create a Workshop folder `mkdir Workshop`. Then go in the folder with `cd Workshop`.
    * Use command `git clone https://github.com/lanl/MILK.git` to download MILK into Workshop.
    * Use command `git clone https://github.com/cinemascience/cinema_debye_scherrer.git` to download Cinema into Workshop.
    * To download Maud, navigate to [Maud Dropbox Windows](https://www.dropbox.com/sh/3l4jpjw7mkc3cfo/AABPqBmJUBC5ufQlLZGtTz93a/windows64?dl=0&preview=Maud.zip&subfolder_nav_tracking=1) and download the zip to anywhere on your computer. Unzip the file and it will make a Maud.zip.
    * You won't be able to download the zip file directly into the Linux directory, but you can find the Ubuntu local files in your file explorer at the bottom of the left side under "Network", then copy :

![image](https://github.com/lanl/MILK/assets/26676287/1e6f71c9-c3f2-4b47-a501-3ea7d8bbe479)
![image](https://github.com/lanl/MILK/assets/26676287/dd572269-c026-4751-ae05-045445d50513)

    * Download Maud.zip from your browser into Ubuntu/

## Via Regular Windows

1. Install Anaconda3 for Windows.

2. Install Visual Studio Code and add Python extensions.
* 
3. Make a "Workshop" folder in C:\temp

4. Clone MILK and Cinema githubs into C:\temp\Workshop.

5. Download Maud from https://www.dropbox.com/sh/3l4jpjw7mkc3cfo/AABPqBmJUBC5ufQlLZGtTz93a/windows64?dl=0&subfolder_nav_tracking=1 and extract the Maud folder into C:\temp\Workshop.

6. Create an examples folder in C:\temp\Workshop for the tutorials later.

## Via WSL in Windows 10

## Via WSL and Windows 11

The instructions in this page is more detailed than usually necessary for a more general Windows user who might not have had Linux experience before. You are free to change many of the specific instructions to suit your own preferences.

# Set up WSL and Visual Studio Code

If you are using Windows 11, the WSL version has upgraded to 2 and the only distributions available are Kali, Debian, and Arch WSL. We recommend installing Debian WSL from Windows store. The installation process will prompt you to setup an admin Debian account, and then your WSL will become available.

Then, download VS Code for windows from the official website. Make sure the option "Add to path" is checked during installation. Then in extensions, install the WSL extensions.

To launch VS code from the Debian terminal (in order to connect VS Code to the Linux system, run the following commands in Debian:

```
sudo apt-get install wget
sudo apt-get update
code .
```

Now you can see VS code launched with WSL terminal available.

# Setup MILK and Anaconda

Install GitHub on the Debian system:

```
sudo apt update
sudo apt install git
```

Check that git is installed with `git --version`

Normally, you are in the /home/username/ directory on the Linux terminal. From here, you might want to create a folder, let's call it "Workshop" you can use whatever you like. Navigate into the folder and download MILK from the repository: `git clone https://github.com/lanl/MILK'.

To install Anaconda, navigate back to the /home/username/ folder with `cd ..` and create a folder `mkdir Downloads`. Navigate into the folder `cd Downloads` and download the Anaconda installation script with `wget [link]`. Replace [link] with the appropriate Linux file link from Anaconda website.

For rest of the steps and more detailed instructions on installing Anaconda and image help, see the link: https://www.how2shout.com/how-to/install-anaconda-wsl-windows-10-ubuntu-linux-app.html

Note: install anaconda with `bash anaconda3...sh` this will allow you to install Anaconda3 for the users. Do not install it in root.

After installing anaconda, close the Debian window then re-open via Microsoft store or other ways, now you will see (base) in front of your username in the Debian terminal. This indicates that anaconda is correctly initialized and you are ready to proceed to MILK installations.

# Installing MILK, Maud, and Cinema

In the git cloned MILK folder, run the command: `conda env create -f environment_full.yml`

This will install all related dependencies. It might take quite some time to complete depending on your computer type and build. This will install the environment called "rietveld" and then you can activate it with `condo activate rietveld`. You can deactivate the environment with `condo deactivate`.

* If the WSL has difficulty continuing from "solving environment" step, consider downloading Anaconda3 for Windows and avoid using WSL. This might be specific to Windows 11 WSL 2 Debian, because we have seen success with Windows 10 WSL 1 Ubuntu.
* If the activation of the environment encounters a lot of conflicts and fails, try downloading an earlier Anaconda version of 2022.10.

Using Windows interface, download Maud for Windows at: https://www.dropbox.com/sh/3l4jpjw7mkc3cfo/AABPqBmJUBC5ufQlLZGtTz93a/windows64?dl=0&subfolder_nav_tracking=1 and unzip into a folder.

Clone the Cinema GitHub with this link: https://github.com/cinemascience/cinema_debye_scherrer

Config MILK with Maud and Cinema:
* Activate rietveld environment with `conda activate rietveld`
* Configure the environment with Maud and Cinema paths with `milk-config.py /path/to/Maud -c /path/to/cinema`
    * Both paths just need to point to the general installed location of Maud and Cinema, instead of needing to specify bin or other subfolders.
* After running milk-config.py, run `conda deactivate` and then `conda activate rietveld` to allow config to take effect. Now typing $MAUD_PATH or $CINEMA_PATH should print out the correct path.