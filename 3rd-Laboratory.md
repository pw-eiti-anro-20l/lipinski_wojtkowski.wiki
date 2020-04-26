Solution is placed in the `lab_3` folder. It consists of:
* a
* a
* a

### Launch

To set the desired robot configuration you have to use `config.launch` file with arguments `a1`, `a2`, `d3`, `alpha2`, `theta1`, `theta2`.

To start the program you have to use `subscriber_test.launch` file. It starts both programs: the one with KDL and the one without it and Rviz.

### Program using no KDL

Core of the non-kdl solution is `nonkdl.py`  file which takes dh parameters from parameter server (using djoint class from `dhjoint.py` to store data) , then receives `JointState` messages from `joint_state_publisher`, updates dh parameters with position changes and calculates transformation matrix, which it converts to quaternion via `quaternion_from_matrix` function from `transformations` library. Then, using `PoseStamped` message it publishes it along with position as `/PoseStamped#` topic where # means number of the joint. The program then repeats the procedure, calculating location for every joint using matrix multiplication (product of previous transformation matrix and transformation matrix for next joint). 

### Program using KDL

It's core is the `SubscribePublish` class, which receives data (`JointState` messages) on the `/joint_states` topic, calculates positions of the joints and publishes them on topics: `/joint1`, `/joint2`, `/joint3`. It stores parameters of the robot in the `Robot` structure and uses `KDL::Frame::DH_Craig1989` function to calculate transformation matrices. The `_publish` method extracts required data from the transformation matrix creates `PoseStamped` message and publishes it on the given topic.

##### Communication scheme
##### Examples