# 1.Install Ubuntu 18,04 LTS 64BIT. 
<br>
Wiki page URL  : https://releases.ubuntu.com/18.04/
<br>
# 2. Install ROS2 Dashing Diademata
## 2.1. Install ROS2
<br>
Wiki page URL : https://index.ros.org/doc/ros2/Installation/Dashing/
<br>
## 2.2. Set the .bashrc file for ROS2 and ROS2-TMS  
dd
gedit ~/.bashrc``
<br>
Add scipt below 
<br>
`
allas sb='source ~/.bashrc
'

source /opt/ros/dashing/setup.bash
source ~/ros2_dashing/install/local_setup.bash
allas ros2env='cd ~/ros2_dashing && colcon build --symlink-install'
`
<br>

# 3. ROS2-TMS 
<br>
## 3.1 Install git 
<br>
```sh
sudo apt-get install git
```
<br>
## 3.2 Git default setting
<br>
```sh
git config --global user.name  YOUR_NAME
git config --global user.email YOUR_EMAIL
git config --global push.default simple
git config --global --add color.ui true
git config --global --list
```
<br>
## 3.3 Pull ROS2-TMS pkg
<br>
```sh
mkdir -p ~/ros2_dashing/src
cd ~/ros2_dashing/src/
git clone　https://github.com/irvs/ros2_tms.git
```
<br>
## 3.4 Build ROS2-TMS pkg
<br>
```sh
cd ~/ros2_dashing/
colcon build --symlink-install
```

