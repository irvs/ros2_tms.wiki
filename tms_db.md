# ROS2-TMS Database (mongodb)

## MongoDB version
* DB version = mongodb 4.0.3
* Tool version = pymongo 2.6.3

## Install pymongo2.6.3
```sh
  sudo apt-get install python3-pip
  python3 -m pip install pymongo==2.6.3
```
## tms_db_manager package

```sh  
  ros2 launch tms_db_manager tms_db_manager.launch 
  ros2 run tms_db_manager tms_db_writer.py
  ros2 run tms_db_manager tms_db_reader.py
  ros2 run tms_db_manager tms_db_publisher.py
```