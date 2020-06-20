## 1. Install Ubuntu 18,04 LTS 64BIT

Wiki page URL  : https://releases.ubuntu.com/18.04/


## 2. Install ROS2 Dashing Diademata
### 2.1. Install ROS2<p>
Wiki page URL : https://index.ros.org/doc/ros2/Installation/Dashing/

### 2.2. Set the .bashrc file for ROS2 and ROS2-TMS  

```sh
gedit ~/.bashrc
```


Add scipt below 


```sh
source /opt/ros/dashing/setup.bash
source ~/ros2_dashing/install/local_setup.bash
allas sb='source ~/.bashrc'
allas ros2env='cd ~/ros2_dashing && colcon build --symlink-install'
```


## 3. Install ROS2-TMS 


### 3.1 Install git 


```sh
sudo apt-get install git
```



### 3.2 Git default setting

```sh
git config --global user.name  YOUR_NAME
git config --global user.email YOUR_EMAIL
git config --global push.default simple
git config --global --add color.ui true
git config --global --list
```


### 3.3 Pull ROS2-TMS pkg


```sh
mkdir -p ~/ros2_dashing/src
cd ~/ros2_dashing/src/
git clone　https://github.com/irvs/ros2_tms.git
```
### 3.3 Install related packages for ROS2_TMS

3.3.1. Omniorb 4.2.3
https://sourceforge.net/projects/omniorb/files/omniORBpy/omniORBpy-4.2.3/

3.3.2. Moveit_msg for ROS2
https://github.com/ros-planning/moveit_msgs/tree/ros2

## 4. Build ROS2-TMS pkg


```sh
cd ~/ros2_dashing/
colcon build --symlink-install
```

