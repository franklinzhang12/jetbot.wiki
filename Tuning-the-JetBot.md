If a program doesn't work quite right due to movement issues, some tuning may be useful. There is also some information provided about how the programs work.

## General
If the JetBot seems to be failing to detect objects while moving, lowering its speed is recommended. You can adjust the speed of each motor for all programs as follows:
1. Open ```~/jetbot/jetbot/robot.py```
1. On the line where ```__init__``` is defined, set left_multiplier and right_multiplier (maximum is 1).

To adjust the JetBot's speed for an individual program, change the ```max_speed``` variable, or find the line
```
robot = Robot()
```
and replace ```Robot()``` with
```
Robot(left_multiplier=0.7, right_multiplier=0.7)
```
or whatever numbers are desired. Note that this overrides any modifications made in robot.py.

## rf-signs-updated.py
There is a lot going on here, and this is a messy program that needs cleaning up. We'll cover the tuning that might be needed for each separate part.

On all three parts, the JetBot blindly makes a [[slight turn | https://github.com/franklinzhang12/jetbot/blob/8753588be3d7fedfcfb8b98e016a127e6929420a/src/rf-signs-updated.py#L158-L177]] in the correct direction before applying the line detection model for the remainder of the turn. This may be adjusted.

Note that the robot does not look for signs while performing road following. It only looks for signs once it determines there is no more road to follow. Also note that [[signs must be placed toward the right side of the robot's field of vision, and reasonably close to the robot | https://github.com/franklinzhang12/jetbot/blob/8753588be3d7fedfcfb8b98e016a127e6929420a/src/rf-signs-updated.py#L153C17-L153C19]]; otherwise they will be ignored.

### U-turn
The JetBot repeatedly turns left until it can find a green line to follow. Tune this [[here | https://github.com/franklinzhang12/jetbot/blob/8753588be3d7fedfcfb8b98e016a127e6929420a/src/rf-signs-updated.py#L315C7-L318]]. The preceding lines also include a brief leftward turn once the JetBot finds a green line, which you may also wish to adjust.

### Left turn
The JetBot checks [[specific conditions | https://github.com/franklinzhang12/jetbot/blob/8753588be3d7fedfcfb8b98e016a127e6929420a/src/rf-signs-updated.py#L240-L252]] on the locations of orange and green lines detected to determine which green lines are viable to follow. It tries to [[follow the best green line | https://github.com/franklinzhang12/jetbot/blob/8753588be3d7fedfcfb8b98e016a127e6929420a/src/rf-signs-updated.py#L257]] (```offset=-0.1``` means that it leans toward turning left when following the line, ```conditions=False``` means that we aren't using the conditions on the green line that are used in the road following state) and [[return to road following if it decides it has completed the turn | https://github.com/franklinzhang12/jetbot/blob/8753588be3d7fedfcfb8b98e016a127e6929420a/src/rf-signs-updated.py#L258C8-L258C8]] (based on the location and size of the green line). If there is no good green line to follow, the JetBot simply [[turns left a bit | https://github.com/franklinzhang12/jetbot/blob/8753588be3d7fedfcfb8b98e016a127e6929420a/src/rf-signs-updated.py#L262-L264]] before trying again. These can all be adjusted.

### Right turn
This comes right after the left turn in the code and uses analogous logic.

### Straight
This comes right before the left turn in the code and uses analogous logic. One quirk is that the robot will [[slowly jiggle forward in different directions | https://github.com/franklinzhang12/jetbot/blob/8753588be3d7fedfcfb8b98e016a127e6929420a/src/rf-signs-updated.py#L224-L231]] if it cannot immediately find a good green line to follow.

### Road following
This runs on [[this function | https://github.com/franklinzhang12/jetbot/blob/8753588be3d7fedfcfb8b98e016a127e6929420a/src/rf-signs-updated.py#L27C1-L52]], applying the conditions to the given line to determine if it's valid to follow. These conditions may be tuned, along with the road following algorithm in lines 41-49 (particularly the speeds given). When the model misses a line, the robot [[moves forward a bit and looks again | https://github.com/franklinzhang12/jetbot/blob/8753588be3d7fedfcfb8b98e016a127e6929420a/src/rf-signs-updated.py#L130C11-L139]] a couple times before deciding to search for signs.

## carfollowing.py
Follows a car by determining its location within the image and turning to face the car if the car is toward one side. Stops if too close, speeds up if too far.

Can tune:
* ```slow_speed``` - the speed of the slower motor when turning
* ```fast_speed``` - the speed of the faster motor when turning
* ```speed_adjustment``` - global speed modifier
* [[Distance thresholds for stopping / speeding up, as well as resulting modified speeds | https://github.com/franklinzhang12/jetbot/blob/8753588be3d7fedfcfb8b98e016a127e6929420a/src/carfollowing.py#L119-L129]]
* [[Logic for when to turn when seeing a vehicle | https://github.com/franklinzhang12/jetbot/blob/8753588be3d7fedfcfb8b98e016a127e6929420a/src/carfollowing.py#L137-L157]] - currently turn left if middle of the vehicle is in the left 40% of the image, turn right if middle is in right 40% of image, and move straight otherwise.

Note: the variable "left" refers to whether the car was last seen on the left side of the image. If it was, and the car is no longer found, the JetBot turns left to search for it. Otherwise, the JetBot turns right to search.