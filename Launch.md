* Launch Gazebo simulator:
```
mon launch centauro_gazebo simple_staircase.launch
```
* Start head mounted laser scanner: 
```
rosservice call /robotcontrol/set_laser_speed 2
```
* Launch SLAM node:
```
mon launch centauro_launch robot_sim_perception_centauro.launch
```