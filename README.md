# week2_task_ros

Notes:

Unable to run ros2 as gazebo unable to launch on PC 
Reverted to ros1 for more stable performance


List of commands:

export TURTLEBOT3_MODEL=burger
roslaunch turtlebot3_gazebo turtlebot3_world.launch
rosrun turtlebot3_teleop turtlebot3_teleop_key
rostopic list
rostopic info cmd_vel
rostopic echo /odom
rostopic hz /scan
roslaunch turtlebot3_gazebo turtlebot3_gazebo_rviz.launch
rosbag record /scan /odom /cmd_vel -o task2
roscore
rosbag info task2.bag
rosbag play task2.bag
