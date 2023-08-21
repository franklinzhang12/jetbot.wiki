# WiFi Setup

1. Connect the Jetson Nano to a monitor, keyboard, and mouse.
1. Turn on the Jetson Nano and login
1. Open a terminal (keyboard shortcut: Ctrl-Alt-T) and use the following command to connect to WiFi:
```
sudo nmcli device wifi connect <SSID> password <PASSWORD>
```
Replace ```<SSID>``` with the name of your network, and ```<PASSWORD>``` with the password. If there is no password needed, simply use
```
sudo nmcli device wifi connect <SSID>
```
Verify that you are connected to WiFi (e.g. by opening the Chromium browser located on the desktop and going to a website).

Alternatively, you may simply connect to WiFi using the Settings or the WiFi icon at the top right of the screen. However, this requires doing the following as well: https://askubuntu.com/a/1409

### Checking the IP
With the Jetson Nano connected to a monitor, keyboard, and mouse, run the following in a terminal:
```
hostname -I
```
The first output will be the IP address. Write this down, ideally on a piece of paper taped to the JetBot.
This IP will remain constant for some time (perhaps a few weeks). Occasionally the IP address will change, and the new IP address can be determined by the process above.
### Remote connection over SSH
While the JetBot is on, you can use this IP address to remotely connect to the JetBot via SSH in a terminal from another device, providing the JetBot's password upon request:
```
ssh jetbot@JETBOTIP
```
This is very convenient and the most common way to connect to the JetBot.
# Set up camera viewing
## GStreamer installation
GStreamer must be installed on another device (such as a laptop) to view the JetBot camera feed remotely.
The installation instructions vary based on the laptop's operating system.
### Windows
Follow the documentation [[here | https://gstreamer.freedesktop.org/documentation/installing/on-windows.html?gi-language=c]]

### Mac
Follow the documentation [[here | https://gstreamer.freedesktop.org/documentation/installing/on-mac-osx.html?gi-language=c]]

To permanently add GStreamer to the path, open ```~/.zshrc``` (or ```~/.bashrc```, if using Bash) and add the following to the end:
```
export PATH=/Library/Frameworks/GStreamer.framework/Versions/1.0/bin:$PATH
```
Then open a new terminal (or run ```source ~/.zshrc``` in the current terminal).

### Linux
GStreamer is included on Linux.
## Laptop setup
On the laptop, open a new terminal and find the IP address of the laptop by running ```ifconfig```. If that fails, run ```hostname -I``` instead. Note the IP address (referred to as LAPTOPIP in later commands on this page) for the next subsection. Then, run the following:
```
gst-launch-1.0 -v udpsrc port=1234  caps = "application/x-rtp, media=(string)video, clock-rate=(int)90000, encoding-name=(string)H264, payload=(int)96" !  rtph264depay ! decodebin ! videoconvert ! autovideosink
```
This must be run any time you wish to view the camera feed remotely.

If there is an error in this command, an Internet search will likely have the solution.

## Camera testing
Check that the camera is plugged in before the JetBot starts. Then SSH into the JetBot and run the following:
```
video-viewer csi://0 rtp://LAPTOPIP:1234 --input-flip=rotate-180
```
You should see the camera feed on the laptop.

# Motors
**Run the setup script every time the JetBot is turned on:**
```
cd ~/jetbot
./setup.sh
```
Then test:
```
cd ~/jetbot/jetbot
python3 motor_test.py
```
If you ever find that the JetBot starts moving unexpectedly or incorrectly, make sure you ran setup.sh, and run motor_test.py.
# Problems
See the [[Troubleshooting]] page.