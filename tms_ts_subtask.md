# tms_ts_subtask
This module contains various subtasks.

## Base Class
SubtaskNodeBase in [subtask_node_base.py](https://github.com/irvs/ros2_tms/blob/master/tms_ts/tms_ts_subtask_project/tms_ts_subtask/subtask_node_base.py)

There are abstract methods as follows. IF you want to add a subtask, create a new class that extends SubtaskNodeBase and override the abstract method.

### node_name() -> str

Set the name of this subtask-node.

### id() -> int

Set ros2-tms id to the return value. Note that you also have to save the subtask and its ros2tms ID in the tms_db(mongoDB).

### service_callback(request, response) -> response

Describe the specific process.

### init_argument() -> dict

