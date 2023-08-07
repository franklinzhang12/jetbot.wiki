# SSH issues
If the ```ssh``` command itself is not recognized on your laptop terminal, some configuration may be needed -- check elsewhere.
If ```ssh``` is available but you are unable to connect, see below.

If the JetBot was just turned on, it takes a moment for it to connect to WiFi, so wait several seconds before SSHing. The WiFi dongle should light up when ready, if it has a light.

If none of the above solve the problem:
1. Connect the JetBot to a keyboard, mouse, and monitor. Turn on the JetBot, but do not login yet. (Restart if you're already logged in.) Is there a WiFi connection icon in the upper right corner? If not, do the following:
   1. Login to the JetBot
   1. Run the ```sudo nmcli ...``` command from the [[WiFi Setup | Setup-and-Testing:-WiFi,-Camera,-Motors#wifi-setup]]
   1. Verify this: https://askubuntu.com/a/1409

2. Login, and then [[check the IP | Setup-and-Testing:-WiFi,-Camera,-Motors#checking-the-ip]] -- it may have changed.

# Motor issues
Before proceeding, ensure that you've run the setup script and tested the motors: [[Motor setup | Setup-and-Testing:-WiFi,-Camera,-Motors#motors]].

* **If one or both motors do not spin,** check that all the connections between the motor controller and the motors are good. Also check the connections between the motor controller and the Jetson Nano. You may also wish to check the voltage at various points while running motor_test.py to determine whether there is a good connection leading to the motor. If a connection has broken, some soldering may be needed to fix it.
* **If one or both motors spins chaotically**: Restart the JetBot, run the setup script, and test again.
* **If one or both motors consistently spins the wrong direction:** check that the pin wiring is correct:
  * Left Motor: Upper wire goes to OUT4 (on motor controller), Lower wire goes to OUT3
  * Right Motor: Upper wire goes to OUT2, Lower wire goes to OUT1
  * Motor controller onnections to Jetson Nano pins:
    * IN1 - 22
    * IN2 - 32
    * VCC - 5V
    * GND - GND
    * IN3 - 23
    * IN4 - 33

You may have to swap a pair of pins to get the motor to spin in the correct direction.

# Camera issues
Start by SSHing into the JetBot (or connecting to a mouse, monitor, or keyboard and opening a terminal):
```
ssh jetbot@IP
```
## Check camera connection
In a terminal, run
```
ls /dev/video*
```
If there are no results, the camera is not detected. There are several possible reasons for this:
* **The JetBot was turned on before the camera was plugged in.** Restart the JetBot (```sudo reboot``` or simply turn it off then back on). The camera will not work if plugged in after the JetBot was already turned on.
* **The camera is plugged in the wrong way.** Ensure that the metal parts of the camera wire are facing the center of the Jetson Nano (so that the blue side is facing away, toward the front), then restart the JetBot.
* **The camera connection is poor.** Make sure that the camera wire is plugged all the way in, with the camera port cover holding it in tightly. The camera wire should not move if you gently tug on it. Also check that the connection between the camera and the wire is good and oriented the correct way (blue facing the same direction as the camera lens).
* **The camera is damaged or is not compatible with the Jetson Nano.** A new camera is required, if you have verified that the camera is plugged in but none of the other issues fixed anything.
## Other camera issues
If the camera is detected, try restarting the JetBot, connecting it to a mouse, monitor, and keyboard (no SSH), and running the following in a terminal:
```
nvgstcapture-1.0
```
You should see the camera feed appear on the monitor connected to the JetBot. If not, but the command still runs, there may be a problem with the camera's compatibility with the Jetson Nano.

Also try running [[Laptop setup for camera | Setup-and-Testing:-WiFi,-Camera,-Motors#laptop-setup]] and the camera testing that follows. If you are having camera issues, that shouldn't work. If none of the above ideas solve your problem, it's more complicated - your best bet is a Google search for the error.