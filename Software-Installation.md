# Prerequisites
The software in this repository is designed for a JetBot powered by a Jetson Nano and using GPIO pins on the Nano to control the motors.
See the [[hardware setup slideshow | https://docs.google.com/presentation/d/191470RC-2yGZsG8j1LmZb6B_40KJz1aC/edit#slide=id.p1]] for details on constructing this JetBot. The Jetson Nano must also have a flashed SD card; instructions are available toward the end of that slideshow.

Before proceeding, make sure the Jetson Nano is connected to WiFi. If not, complete the [[WiFi Setup | Setup-and-Testing:-WiFi,-Camera,-Motors#wifi-setup]].
# Installation

Clone the repo and install necessary packages, including jetson-inference:
```
cd ~
git clone https://github.com/franklinzhang12/jetbot.git
./jetbot/install.sh
source ~/.bashrc
```
When prompted, press the spacebar to select PyTorch for installation

Cloning in the home directory is not required. However, if you choose not to, https://github.com/franklinzhang12/jetbot/blob/8753588be3d7fedfcfb8b98e016a127e6929420a/install.sh#L34C1-L34C70
should be changed to replace "/home/jetbot/jetbot" with the path to the jetbot directory that you cloned.

Also, the ```cd``` commands in this wiki assume that the jetbot repo is in the home directory.

# TensorFlow (optional)
TensorFlow is not required to run any of the code, but we have provided a script to install it on the Jetson Nano if desired.
```
cd ~/jetbot
sh ./tf_install.sh
```
Note that the building of wheels for h5py and numpy take a while.