### Installing the Centauro Simulator
Skip this if the centauro gazebo simulator is installed. It is assumed that you have ROS Indigo running on an Ubuntu 14.04 dist. 
* Install the whole centauro repository-collection. You can find the instructions [here](https://www.centauro-project.eu:444/centauro/centauro/wikis/home "Centauro Git"). Note: Switch to "ubo_gazebo" branch in the centauro repository. 

### Staircase Detection Package
* Clone repository:
```
cd 
cd <catkin_workspace>/src
git clone https://github.com/abhishekchou/staircase_detection.git
catkin build staircase_detection
```