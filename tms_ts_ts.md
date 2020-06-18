# Task Scheduler

## how to run

## 1. run tms_db

```sh
ros2 launch tms_db_manager tms_db_manager.launch.py
```
## 2. Run tms_ts
```sh 
$ ros2 launch tms_ts_launch tms_ts_action.launch.py
```

### launch

* tms_ur_text_recognizer_project
Convert japanese text to task call.

* tms_ts_task_manager_project
Convert task call to subtask_node call. 

* tms_ts_subtask_project
Convert subtask_node call to actual method.

### depreceated projects

* tms_ts_ts_project
(depreceated).