Solution is placed in the `lab_4` folder.

## Joint interpolation

Programme consists of two nodes: `jint`, which provides the interpolation service and `jcmd`, which calls this service. Interpolation service is defined in the `srv/jint_control_srv.srv` file. The request contains vector of positions of the joints, duration of the movement and type of interpolation; response contains a return message.

The interpolation fails if the goal exceeds set limits or the movement duration is less or equal 0.
#### Linear interpolation
Equation of the interpolating function for <img src="https://render.githubusercontent.com/render/math?math=t_0=0&mode=inline" />:

<img src="https://render.githubusercontent.com/render/math?math=\Large x%28t%29=x_1-t_1\cdot\frac{x_1-x_0}{t_1-t_0}%2Bt\cdot\frac{x_1-x_0}{t_1-t_0}=x_0%2Bt\cdot\frac{x_1-x_0}{t_1}" />

#### Cubic interpolation
Equation of the interpolating function for <img src="https://render.githubusercontent.com/render/math?math=t_0=0&mode=inline" />:

<img src="https://render.githubusercontent.com/render/math?math=\Large x%28t%29%3D%5Cfrac%7Bx_0t_1-x_1t_0%7D%7Bt_1-t_0%7D%2B%5Cfrac%7Bt_1t_0%28t_1%2Bt_0%29%28x_1-x_0%29%7D%7B%28t_1-t_0%29%5E3%7D%2Bt%5Cleft%28%5Cfrac%7Bx_1-x_0%7D%7Bt_1-t_0%7D-%5Cfrac%7B%28x_1-x_0%29%28t_1%5E2%2B4t_1t_0%2Bt_0%5E2%29%7D%7B%28t_1-t_0%29%5E3%7D%5Cright%29%2Bt%5E2%5Ccdot%5Cfrac%7B3%28x_1-x_0%29%28t_1%2Bt_0%29%7D%7B%28t_1-t_0%29%5E3%7D-t%5E3%5Ccdot%5Cfrac%7B2%28x_1-x_0%29%7D%7B%28t_1-t_0%29%5E3%7D" />
<img src="https://render.githubusercontent.com/render/math?math=\Large \quad=x_0%2Bt^2\cdot\frac{3%28x_1-x_0%29}{t_1^2}-t^3\cdot\frac{2%28x_1-x_0%29}{t_1^3}" />

### Tests
#### Communication
[[images/ANRO_LAB4_communication.png | width=1000px]]
There is also a service call from `jcmd` to `jint`. It is, however impossible to present that sing `rqt_graph`.

#### Example
[[images/ANRO_LAB4_tr_plot.png|width=1000px]]

[[images/ANRO_LAB4_path.png|width=1000px]]

Trajectories of three joints while executing two calls. First position is `[1.57, 1.57, -0,25]` , the second one - `[-1.57, 0, 0]`. The first call requires **linear** interpolation, whereas second **cubic** interpolation.

## Position interpolation

Program uses one compulsory node - `oint_server` which provides `oint_srv` interpolation service. There are two ways of accessing this service: through a script that passes its arguments to server or through an extra "demo" node which follows the pre-programmed path. The program interpolates position using linear interpolation and updates it using PoseStamped messages. Thanks to using move_duration argument speed of travel can be set up (in 10ths of second, passed by an integer)
#### Communication
![](https://user-images.githubusercontent.com/58732971/81497078-69843380-92bc-11ea-903e-f7231fb9b50d.png)

Similarily to jint there is also an oint_control node calling for service but it's not active permanently 

#### Test

Picture below shows logged trajectory from demo file, which includes orientation and speed (time between each arrow is the same)

![](https://user-images.githubusercontent.com/58732971/81498145-82441780-92c3-11ea-9064-4867d9abc20f.png)

[[images/ANRO_LAB4_oint_pos.png|width=1000px]]

[[images/ANRO_LAB4_oint_orient.png|width=1000px]]

Plots of position and orientation of the point in time.

## How to use:

`roslaunch lab_4 display.launch`

`roslaunch lab_4 oint.launch` - this file launches `oint` and `oint_demo` nodes

`roslaunch lab_4 jint.launch` - this file launches `jint` and `jcmd` nodes 

To use a script with arguments from console:

-switch to `lab_4/src` folder

-run `./oint_client.py x y z r p ya t` 

`x y z` is self explanatory

`r` - roll

`p` - pitch

`ya` - yaw

`t` is optional, default 10 seconds 

