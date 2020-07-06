# Task Scheduler
Task scheduler(TMS_TS) executes service tasks by combining various subtasks which are divided into separate tasks.

src: https://github.com/irvs/ros2_tms/tree/master/tms_ts/tms_ts_launch_project

## How to run

### 1. Run tms_db

```sh
ros2 launch tms_db_manager tms_db_manager.launch.py
```
### 2. Run tms_ts
```sh 
$ ros2 launch tms_ts_launch tms_ts_action.launch.py
```

### launch

|name|content|
|----|------|
|tms_ur_text_recognizer_project|subscribe a text and publish task|
|tms_ts_task_manager_project|subscribe task and publish subtask_node|
|tms_ts_subtask_project|subscribe subtask_node and order physical action. [wiki](https://github.com/irvs/ros2_tms/wiki/tms_ts_subtask) |

