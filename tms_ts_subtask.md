# tms_ts_subtask
This module contains various subtasks.

## Base Class
SubtaskNodeBase in [subtask_node_base.py](https://github.com/irvs/ros2_tms/blob/master/tms_ts/tms_ts_subtask_project/tms_ts_subtask/subtask_node_base.py)

There are abstract methods as follows. IF you want to add a subtask, create a new class that extends SubtaskNodeBase and override the abstract method.

### node_name() -> str

Set the name of this subtask-node.

### id() -> int

Set ros2-tms id to the return value. Note that you also have to save the subtask and its ros2-tms ID in the tms_db(mongoDB).

### service_callback(request, response) -> response

Describe the specific process.

### init_argument() -> dict [optional]

## subtask_nodes.py
https://github.com/irvs/ros2_tms/blob/master/tms_ts/tms_ts_subtask_project/tms_ts_subtask/subtask_nodes.py

| ros2-tms ID | name | description |
| --- | --- | --- |
| 9001 | subtask_move | |
| 9300 | subtask_speaker_announce | |
| 9900 | subtask_wait | |

## subtask_nodes_bed.py
This script contains the various SubtaskNode of tms_rc_bed. (cf. tms_rc_bed)
https://github.com/irvs/ros2_tms/blob/master/tms_ts/tms_ts_subtask_project/tms_ts_subtask/subtask_nodes_bed.py

| ros2-tms ID | name | description |
| --- | --- | --- |
| 9100 | subtask_bed_link_up | |
| 9101 | subtask_bed_link_down | |
| 9102 | subtask_bed_head_up | |
| 9103 | subtask_bed_head_down | |
| 9104 | subtask_bed_foot_up | |
| 9105 | subtask_bed_foot_down | |
| 9106 | subtask_bed_height_up | |
| 9107 | subtask_bed_height_down | |

