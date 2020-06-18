# 1.Install Ubuntu 18,04 LTS 64BIT. 
<p>
Wiki page URL  : https://releases.ubuntu.com/18.04/
</p>

# 2. Install ROS2 Dashing Diademata
## 2.1. Install ROS2
<p>
Wiki page URL : https://index.ros.org/doc/ros2/Installation/Dashing/
</p>  

## 2.2. Set the .bashrc file for ROS2 and ROS2-TMS  
<p>

```sh
gedit ~/.bashrc
```
</p>

Add scipt below 
<br>
```sh
source /opt/ros/dashing/setup.bash
source ~/ros2_dashing/install/local_setup.bash
allas sb='source ~/.bashrc'
allas ros2env='cd ~/ros2_dashing && colcon build --symlink-install'
```
<br>

# 3. Install ROS2-TMS 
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

