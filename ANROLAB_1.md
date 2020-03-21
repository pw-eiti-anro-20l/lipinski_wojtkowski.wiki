Simple turtlesim modification to use `W A S D` instead of arrow keys

How to launch the application:
1. terminal: `roscore`
2. terminal: `roslaunch beginner_tutorials ANRO_lab1.launch` 

How to use (default controls): 
* W - forward
* S - backward
* A - rotate left
* D - rotate right

In order to change controls, parameters (`forward`, `back`, `right`, `left`) defined in `ANRO_lab1.launch` must be modified.

### Structure
The controller (`talker.py`) of the application is based on [`teleop_twist_keyboard.py`](https://github.com/ros-teleop/teleop_twist_keyboard/blob/master/teleop_twist_keyboard.py). The controller uses topic `/turtle1/cmd_vel` to communicate with the turtlesim.

### Communication in the program
[[images/ANRO_LAB1_scheme.png]]
