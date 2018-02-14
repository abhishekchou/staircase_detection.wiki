Skip this if the centauro gazebo simulator is installed. 
# Installing the Centauro Simulator
1) install the whole centauro repository-collection. You can find a instruction [here](https://www.centauro-project.eu:444/centauro/centauro/wikis/home "Centauro Git")
2) start gazebo "mon launch centauro_gazebo simple_staircase.launch"
3) start laser scanner "rosservice call /robotcontrol/set_laser_speed 2"
4) start SLAM "mon launch centauro_launch robot_sim_perception_centauro.launch"