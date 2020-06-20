# tms_rc_double

This package is for move Double2 (Double robotic Co.) on ROS2. 

## Setting

* Set the IP address of the ROS2-TMS Server(double_control.cpp) as same as IP of the application(Doublerobotics)


* Setting
* Vicon

```ros2 run tms_ss_vicon vicon_stream```

* tf_node

```ros2 run tf_node tf_node```

* tms_rc_bot

```ros2 launch tms_rc_bot navigation2.launch.py```

* Twist2vector3

```ros2 run tms_rc_double convert_twist2vector3.py```

* Run double


```ros2 run tms_rc_double double_node.py```

