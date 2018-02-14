### Installing the Centauro Simulator
Skip this if the centauro gazebo simulator is installed. It is assumed that you have ROS Indigo running on an Ubuntu 14.04 dist. 
* Install the whole centauro repository-collection. You can find the instructions [here](https://www.centauro-project.eu:444/centauro/centauro/wikis/home "Centauro Git"). Note: Switch to "ubo_gazebo" branch in the centauro repository. 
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

### Staircase Detection Package
* Clone repo in root catkin workspace:
```
cd 
cd <catkin_workspace>/src
git clone https://github.com/abhishekchou/staircase_detection.git
catkin build staircase_detection
```