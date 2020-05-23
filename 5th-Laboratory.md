Solution is placed in the `lab_5` package.
## Launch

In order to start the programme you have to launch two files:
* `display.launch` launches Rviz and loads the model of the robot.
* `ikin.launch` launches the sample presentation of the inverse kinematics.

## Inverse kinematics

<img src="https://render.githubusercontent.com/render/math?math=\Large c\theta_2=\frac{x^2%2By^2-a_1^2-a_2^2}{2a_1a_2}" />
<br />
<img src="https://render.githubusercontent.com/render/math?math=\Large \theta_2=\pm arccos%28c\theta_2%29" />
<br />
<img src="https://render.githubusercontent.com/render/math?math=\Large \theta_1=atan2\left%28-a_2s\theta_2x%2B%28a_1%2Ba_2c\theta_2%29y,%28a_1%2Ba_2c\theta2%29x%2Ba_1s\theta_2y\right%29" />
<br />
<img src="https://render.githubusercontent.com/render/math?math=\Large d_3=-\frac{d_3^{max}}{2}-z" />

Analytic equations used to calculate positions of the joints.

##### Communication

[[images/ANRO_LAB5_communication.png|width=1000px]]

##### Tests

Test trajectory is:
* rectangle with nodes: `(2, 0, 0), (2, 0, -0.25), (1.5, 0.5, 0), (1.5, 0.5, -0.25)`
* circle with radius `0.25` and centre in `(1.75, 0, -0.25)`
<div align="center">
[[images/ANRO_LAB5_robot.png|width=1000px]]

[[images/ANRO_LAB5_oint_plot.png|width=1000px]]

Requested trajectory

[[images/ANRO_LAB5_manip_plot.png|width=1000px]]

Actual trajectory
</div>

The trajectories are identical, therefore the algorithm works.