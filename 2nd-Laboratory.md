Solution to the task is palced in the `LAB_2` package. It is composed of:
* A program creating 'config.yaml' file from given DH prameters.  (`src` catalogue)
* Robot's model with fixed or moving joints (`urdf` catalogue), which are parametrized with a configuration file (`config` catalogue)
* Files launching Rviz and publishing the robot's model (`launch` catalogue)
### Launching the program
1. To launch the visualisation you may use one of two files:
   * `display.launch` starts Rviz, `robot_state_publisher` and `joint_state_publisher` allowing the robot's model to be shown in Rviz. It also lets the user to manipulate the joint's of the model.
   * `display_static`.launch` starts Rviz and `robot_state_publisher`. It presents only the static version of the robot.
2. `config.launch` can be used to set up the configuration of the robot. Available arguments (with default values):
   * `a1:=1`
   * `a2:=1`
   * `theta1:=0`
   * `theta2:=0`
   * `alpha2:=3.1415`
   * `d3:=0`

   These arguments are parameters of this robot:
<div markdown="1" align="center">

|     |a<sub>i-1</sub>|α<sub>i-1</sub>|d<sub>i</sub>|θ<sub>i</sub>|
|:---:|:-------------:|:-------------:|:-----------:|:-----------:|
|  1  |       0       |       0       |      0      |θ<sub>1</sub>|
|  2  | a<sub>1</sub> |       0       |      0      |θ<sub>2</sub>|
|  3  | a<sub>2</sub> | α<sub>2</sub> |d<sub>3</sub>|      0      |

</div>

### Communication structure
<div markdown="1" align="center">
[[images/ANRO_LAB2_scheme.png]]
</div>

### DH to RPY conversion
The program uses `KDL` library and it's core is based on the function
```c
KDL::Frame::DH_Craig1989(double a, double alpha, double d, double theta)
``` 
Rotation matrix and translation vector are obtained from the `Frame` object, the matrix is converted to **RPY** and then everything is printed to the `confg.yaml` file. Operation is repeated for each joint.

To set the configuration parameters you have to use `config.launch` with parameters listed above.
### Robot's model
Joints 1 and 2 are rotary (continuous in `urdf` notation), joint 3 is prismatic with movement range (in z axis) from `-d3` to `0`.
<div markdown="1" align="center">
[[images/ANRO_LAB2_robot.png]]
</div>

### Tests
<div markdown="1" align="center">

|a<sub>1</sub>|a<sub>2</sub>|d<sub>3</sub>|α<sub>2</sub>|θ<sub>1</sub>|θ<sub>2</sub>|
|:-----------:|:-----------:|:-----------:|:-----------:|:-----------:|:-----------:|
|      2      |     0.5     |     0.5     |    0.785    |      0      |    0.785    |

[[images/ANRO_LAB2_robot_pic1.png|width=750px]]

|a<sub>1</sub>|a<sub>2</sub>|d<sub>3</sub>|α<sub>2</sub>|θ<sub>1</sub>|θ<sub>2</sub>|
|:-----------:|:-----------:|:-----------:|:-----------:|:-----------:|:-----------:|
|      1      |      1      |     0.5     |   3.1415    |      0      |      0      |

[[images/ANRO_LAB2_robot_pic2.png|width=750px]]
</div>