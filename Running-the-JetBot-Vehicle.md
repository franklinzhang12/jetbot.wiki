# Setting up for remote control
### Connecting
If not already connected, SSH into the JetBot:
```
ssh jetbot@IP
```
IP should be the IP address of the JetBot; type in a password as required.
### Enabling motors
Run the setup script each time the JetBot turns on, if wanting to run anything requiring motors:
```
cd ~/jetbot
./setup.sh
```
### Camera viewing
If wanting to view the camera feed remotely, run the following on a _separate device_ with GStreamer installed:
```
gst-launch-1.0 -v udpsrc port=1234 \
 caps = "application/x-rtp, media=(string)video, clock-rate=(int)90000, encoding-name=(string)H264, payload=(int)96" ! \
 rtph264depay ! decodebin ! videoconvert ! autovideosink
```

# Running inference code
```cd ~/jetbot/src```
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