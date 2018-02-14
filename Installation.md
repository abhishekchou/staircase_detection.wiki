Skip this if the centauro gazebo simulator is installed. It is assumed that you have ROS Indigo running on an Ubuntu 14.04 dist. 
# Installing the Centauro Simulator
1. Install the whole centauro repository-collection. You can find the instructions [here](https://www.centauro-project.eu:444/centauro/centauro/wikis/home "Centauro Git")
2. Start gazebo `mon launch centauro_gazebo simple_staircase.launch`
3. Start Laser scanner `rosservice call /robotcontrol/set_laser_speed 2`
4. Start SLAM `mon launch centauro_launch robot_sim_perception_centauro.launch`