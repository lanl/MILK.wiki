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

