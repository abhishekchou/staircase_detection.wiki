### Installing the Centauro Simulator
Skip this if the centauro gazebo simulator is installed. It is assumed that you have ROS Indigo running on an Ubuntu 14.04 dist. 
1. Install the whole centauro repository-collection. You can find the instructions [here](https://www.centauro-project.eu:444/centauro/centauro/wikis/home "Centauro Git"). Note: Switch to "ubo_gazebo" branch in the centauro repository. 
2. Launch Gazebo simulator:
```
mon launch centauro_gazebo simple_staircase.launch
```
3. Start head mounted laser scanner: 
```
rosservice call /robotcontrol/set_laser_speed 2
```
4. Launch SLAM node:
```
mon launch centauro_launch robot_sim_perception_centauro.launch
```