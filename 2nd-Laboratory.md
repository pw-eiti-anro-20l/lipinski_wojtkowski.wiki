Solution to the task is palced in the `LAB_2` folder. It is composed of:
* A program converting DH parameters to coordinates in `.yaml` file formated as **XYZ**+**RPY** (`src` catalogue)
* Robot's model with fixed or moving joints (`urdf` catalogue), which are parametrized with a configuration file (`config` catalogue)
* Files launching Rviz and publishing the robot's model (`launch` catalogue)
### Launching the program
In order to launch the program two files must be used:
1. `rviz.launch` starts the configured Rviz program (**1st** terminal).
2. `display.launch` starts the `robot_state_publisher` and `joint_state_publisher` allowing the robot's model to be shown in Rviz. It also lets the user to manipulate the joint's of the model (**2nd** terminal).
3. `config.launch` can be used to set up the configuration of the robot. Available arguments (with default values):
   * `a1:=1`
   * `a2:=1`
   * `theta1:=0`
   * `theta2:=0`
   * `alpha1:=3.1415`
   * `d3:=0`
   These arguments are parameters of this robot:**TODO: DH params table**

### DH to XYZ+RPY conversion
The program uses `KDL` library and it's core is based on
```c
KDL::Frame::DH(double a, double alpha, double d, double theta)
``` 
The easiest way to use it is via `config.launch` file. Otherwise the user must pass 6 arguments (the ones above, just in a format `-a1=1`).
### Robot's models



### Tests
