In order to use GraspIt! with ROS.  Refer to the https://github.com/graspit-simulator/graspit-ros package.  GraspIt! is a git submodule for the graspit-ros ros package.  

If you want to write a ros package that interacts with GraspIt!, create a new ros package that is also a GraspIt! plugin.  For example look at:
https://github.com/CURG/graspit_moveit_plugin.git

The graspit_moveit_plugin creates a new dialogue window when graspit starts up.  It has options to send the current planning scene in GraspIt! to MoveIt!, it also has a button that will publish the current Grasp.  You will have to write an additional node that subscribes to the grasp published by graspit and does something with it. 