Welcome to the ROS_Tutorials wiki!

# ROS_Tutorials
Beginners tutorials for learning **ROS**, **TF**, **Configuring and Using the Navigation Stack**, **Movelt** and **Gazebo**. These tutorials were done in **ubuntu 16.04 LTS** and in **Kinetic ROS version**.

More information on ROS can be consulted in the case Documents.

## Working with GitHub

See page https://guides.github.com/activities/hello-world/ for knowing the basics of GitHub, like commits, merge and pull concepts. 

## ROS

The package for the ROS tutorials is the **beginner_tutorials**.

Tutorials for ROS in: http://wiki.ros.org/ROS/Tutorials. Every tutorial, from Beginner and Intermediate Level, are working fine and are very good to understand.

## TF

The packadge for the TF tutorials are the **learning_tf**, **robot_setup_tf** and **r2d2**. 

Tutorials for TF in: http://wiki.ros.org/tf/Tutorials. For doing the tutorials you can choose from python or c++ languages. For a better understanding, you can also do the tutorial twice for both languages. In this package, I did just for python language.

Note 1: If you did just the python tutorials, the tutorial called **Debugging tf problems** is not very complete. Since you will be working with c++ file and you have to add:
  - Code into the bottom of CMakeLists.txt to allow the c++ file compilation
  		add_executable(turtle_tf_listener_debug src/turtle_tf_listener_debug.cpp)
		target_link_libraries(turtle_tf_listener_debug ${catkin_LIBRARIES})
  - Create a new lanch file called start_debug_demo.launch to call python and c++ files.

 Note 2: The package **geometry_tutorial** was cloned from https://github.com/ros/geometry_tutorials, since this package is used in the tutorial **Using Stamped datatypes with tf:: MessageFilter** and the default package was corrupt and missing files.

Note 3: For the tutorial **Using urdf with robot_state_publisher** is necessary to install the robot_state_publisher package though: 
        sudo apt-get install ros-kinetic-robot-state-publisher
Further, in the rviz the fixed referential is the Odom referential.

## Configuring and Using the Navigation Stack

The package for the Configuring and Using the Navigation Stack tutorials is the **my_robot_name_2dnav**.

Tutorials for **Configuring and Using the Navigation Stack** in: http://wiki.ros.org/navigation/Tutorials. This tutorial is a step by step for configuring your own robot sensors. Thus, you will have to put the sensor drive names on the launch file and configure everything as the tutorial explains. Since I did not have a real robot and sensors, I read and understood the tutorials, creating the files needed for future tuning of the files.

Note 1: The tutorial **Setting up your robot using tf** appears also in the TF tutorials.

Note 2: The tutorial **Setup and Configuration of the Navigation Stack on a Robot** must be done first that the **Basic Navigation Tuning Guide** tutorial.

## MoveIt

The package for the MoveIt is the **panda_moveit_config**.

The MoveIt! Setup Assistant is in: http://docs.ros.org/kinetic/api/moveit_tutorials/html/doc/setup_assistant/setup_assistant_tutorial.html. 

Note 1: In this tutorial, the robot fourth joint limit is -0.0698 rad and not 0, since the real robot joint limit is [-176, -4] [°], as presented in the robot datasheet.

## Gazebo

The Gazebo Tutorial is in: http://gazebosim.org/tutorials?cat=connect_ros. All the files from these tutorials are in the case **Gazebo**

Note 1: In the tutorial **Intermediate: Control plugin** to install Gazebo headers you must see your version of Gazebo for doing **sudo apt install libgazebo8-dev** and replace the 8 for the number of your Gazebo version. For killing the Gazebo server use the command **killall gzserver**. Further in the file **velodyne.world** put <plugin name="velodyne_control" filename="./libvelodyne_plugin.so"/> instead of <plugin name="velodyne_control" filename="libvelodyne_plugin.so"/>.

Note 2: The Advanced tutorials are only advisable if you want to contribute to Gazebo development.