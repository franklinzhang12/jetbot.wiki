This page describes how to run the models on the JetBot.

# Setting up for remote control
These are steps that must be taken each time the JetBot is started.
### Connecting
If not already connected, SSH into the JetBot from a remote device:
```
ssh jetbot@IP
```
IP should be the IP address of the JetBot; type in the JetBot's password as required.

If you cannot connect, the IP address may have changed from when you last used it. See [HERE] for how to determine the new IP address.
### Enabling motors
Run the setup script each time the JetBot turns on, if wanting to run anything requiring motors:
```
cd ~/jetbot
./setup.sh
```
Enter the JetBot's password as requested.
### Camera viewing (optional but recommended)
If wanting to view the camera feed remotely, a separate computer (ideally a laptop) with GStreamer is needed. See the [[setup page | Setup and Testing: WiFi, Camera, Motors]] for GStreamer installation instructions.

On the laptop, open a new terminal and find the IP address of the laptop by running ```ifconfig```. If that fails, run ```hostname -I``` instead. Note the IP address for later (referred to as LAPTOPIP in later commands on this page). Then, run the following:
```
gst-launch-1.0 -v udpsrc port=1234  caps = "application/x-rtp, media=(string)video, clock-rate=(int)90000, encoding-name=(string)H264, payload=(int)96" !  rtph264depay ! decodebin ! videoconvert ! autovideosink
```
If this is already running on the laptop, no action is needed, though sometimes it may help to stop GStreamer (CTRL+C) and then run the command again.

If running Python inference code on the JetBot, an additional step will be needed -- see below.

# Basic Object Detection
If you simply wish to run the basic object detection model that comes pretrained with jetson-inference (detecting people, chairs, laptops, etc), the motor setup is not needed, but the camera viewing is. Then run the following, replacing LAPTOPIP with the correct IP:
```
detectnet csi://0 rtp://LAPTOPIP:1234 --input-flip=rotate-180
```
On the laptop, you should see the camera feed with bounding boxes drawn on top. For more information, check out the [jetson-inference guide on this](https://github.com/dusty-nv/jetson-inference/blob/master/docs/detectnet-camera-2.md) and the [jetson-inference GitHub](https://github.com/dusty-nv/jetson-inference) in general.

# Running Python inference code that moves the JetBot
All of these require enabling the motors as described above. Setting up the camera viewing is also recommended.

Next, on the JetBot, ensure you are in the src directory:
```
cd ~/jetbot/src
```
If viewing the camera remotely, open the file you wish to run (e.g. using Vim) and change the IP to match the IP of the laptop. (If you have previously set the IP, no action is needed here.)
* In most programs, near the top there will be an IP variable that is a string containing an IP address. Edit it to match your IP address.
* In carfollowing.py, the IP address is in the middle of line 80. In corridor.py, it's in line 60. In both cases, it looks something like this:
```
... "rtp://LAPTOPIP:1234" ...
```
Change the IP address only, and not ```rtp://``` or ```:1234```.
Then run the desired code below.
### Running track (left/right/u-turn + road following)
```
sudo python3 rf-signs-updated.py --flip-method=rotate-180
```

### Car following
```
sudo python3 carfollowing.py --flip-method=rotate-180
```

### Running the corridor
```
sudo python3 corridor.py --flip-method=rotate-180
```
See [[Tuning the JetBot]] for details on how to tune the vehicle.