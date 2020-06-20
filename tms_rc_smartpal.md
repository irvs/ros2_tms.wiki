# TMS_RC_Smartpal

This is developed as a package of smartpal for using ROS2_TMS, which is distinguished with two control part, Ros2 service and Sp5(hardware drive developed by Yasukawa electronic Co.) as below. As packages that is needed in tms_rc_smartpal, omniorb 4.2 and Moveit_msg is not included in official installation of ROS2 Dashing Diademata. Therefore, before you Install this package, the writer highly recommends to make sure to install those packages. Regarding installation of those, please check a section of "Installation" in ROS2_TMS wiki.

![Structure_rc_smartpal](https://user-images.githubusercontent.com/44196066/85200969-97867a00-b336-11ea-84a5-c4297ee67975.png)

<br>

## How to run

### 1. Access Smartpal's PC 

(Warning) Please make sure of 53V voltage power supply on Smartpal.

In case of Smartpal PC @ Bsen  
- User name : common  
- IP address : 192.168.4.146 

```sh
ssh (Smartpal PC's user name)@(Smartpal PC's IP address)
```
<br>


### 2. On the Smartpal's PC

```sh
(terminal 1)
./start_omniNames
```


```sh
(terminal 2)
ros2 run tms_rc_smartpal_control smartpal5_control

ros2 service call /smartpal_server1 tms_msg_rc/srv/TurtlebotControl "{unit: x, cmd: y}"

```

* x,y can be optionally chosen, depending on what you want to move
