# Installation

The latest release of the project can be downloaded [here](https://github.com/KyleS22/friendly_ground_truth/releases/latest).

Older versions can be found on the [releases page](https://github.com/KyleS22/friendly_ground_truth/releases)

Download the binary for your preferred operating system and follow the instructions below.

## Quick Links
[Windows](#Windows)

[Ubuntu](#Ubuntu)

[MacOs](#MacOs)

## Windows
A windows package can be downloaded [here](https://github.com/KyleS22/friendly_ground_truth/releases/latest/download/friendly_gt-windows.zip).

Unzip the package, and run `friendly_gt-installer.exe`.  It will install the necessary files and create a shortcut in the start menu.

If you really don't want to install it, you can navigate into the `friendly_gt` folder, find the `friendly_gt.exe` file, and run it from there.

NOTE: If windows gives a popup saying that "it protected you from a file", click on "more info", and then "run anyways".

### Troubleshooting
Permission denied errors:
- Check that you are an administrator
- Try changing the file permissions to be executable
- Perhaps anti-virus is interfering?

## Ubuntu
An Ubuntu version of the app can be downloaded [here](https://github.com/KyleS22/friendly_ground_truth/releases/latest/download/friendly_gt-ubuntu.zip).

The zip file contains an executable binary file, an image, and a bash script that will install the application.  

If you want the application to be runnable from the Ubuntu applications menu, or from any location in the terminal, run the installation script.  The application will be moved to `~/bin` and the script will check if this is on your `PATH`.  If it is not, you will be asked if you wish to add it.  A prompt for a .bashrc file will appear.  Leaving it blank will use the default `.bashrc`, but you can specify a different bash profile, such as `.bash_profile` if you have one set up.

If you do not use the installation script, you will need to change the permissions of the binary file to be executable, and then you can run it as any other binary file.

### Copy-pasta:
#### Install
```
wget https://github.com/KyleS22/friendly_ground_truth/releases/latest/download/friendly_gt-ubuntu.zip
unzip friendly_gt-ubuntu.zip
cd friendly_gt_ubuntu
bash install_friendly_gt.sh
```

At this point, if no prompt appears, the application has been installed.

It can be run by typing `friendly_gt` from any location.

Otherwise:
```
Add ~/bin to your path? (Y/N): yes
Specify bash profile file (blank uses ~/.bashrc): ~/.bash_profile # This can be left blank if you prefer
```

#### Don't Install
```
wget https://github.com/KyleS22/friendly_ground_truth/releases/latest/download/friendly_gt-ubuntu.zip
unzip friendly_gt-ubuntu.zip
cd friendly_gt_ubuntu
chmod u+x friendly_gt_ubuntu-latest
./friendly_gt_ubuntu-latest
```
## MacOs
A MacOs binary can be downloaded [here](https://github.com/KyleS22/friendly_ground_truth/releases/latest/download/friendly_gt_macos-latest). 

You will need to change the permissions of the binary file to be executable, and then you can run it by double clicking it in the file browser, or by navigating to it in the terminal and typing `./friendly_gt_macos-latest`.

Copy-pasta:
```
wget https://github.com/KyleS22/friendly_ground_truth/releases/latest/download/friendly_gt_macos-latest
chmod u+x friendly_gt_macos-latest
./friendly_gt_macos-latest
```
An experimental MacOs application bundle can be downloaded [here](https://github.com/KyleS22/friendly_ground_truth/releases/latest/download/friendly_gt_macos-app.zip).  This bundle has not been fully tested, and may not work at all.  It should be runnable just like any other mac app bundle once you have unzipped it.  If you encounter problems with this bundle, please leave a [Bug Report](https://github.com/KyleS22/friendly_ground_truth/issues).