Solution to the task is palced in the `LAB_2` folder. It is composed of:
* A program converting DH parameters to coordinates in `.yaml` file formated as **XYZ**+**RPY** (`src` catalogue)
* Robot's model with fixed or moving joints (`urdf` catalogue), which are parametrized with a configuration file (`config` catalogue)
* Files launching Rviz and publishing the robot's model (`launch` catalogue)
### DH to XYZ+RPY conversion
The program is based on the library function `KDL::Frame::DH(double a, double alpha, double d, double theta)`. 
```c
KDL::Frame frame = KDL::Frame::DH(dh_params[i][0], dh_params[i][1], dh_params[i][2], dh_params[i][3]);
double roll, pitch, yaw;
frame.M.GetRPY(roll, pitch, yaw);
config << "joint" << i+1 << ": {\n";
config << " rpy: \"" << roll << " " << pitch << " " << yaw << "\",\n";
config << " pos: \"" << frame.p.x() << " " << frame.p.y() << " " << frame.p.z() << "\",\n}\n";`
```
### Robot's models

### Launching the program

### Tests
