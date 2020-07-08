# tms_ts_subtask
This module contains various subtasks.

## Base Class
SubtaskNodeBase in [subtask_node_base.py](https://github.com/irvs/ros2_tms/blob/master/tms_ts/tms_ts_subtask_project/tms_ts_subtask/subtask_node_base.py)

There are abstract methods as follows. If you want to add a subtask, create a new class that extends SubtaskNodeBase and override the abstract method.

### node_name(self) -> str

Set the name of this subtask-node.

### id(self) -> int

Set ros2-tms id to the return value. Note that you also have to save the subtask and its ros2-tms ID in the tms_db(mongoDB).

### service_callback(self, request, response, goal_handle) -> response

Describe the specific process.

Subtask argument is included in request(dict). (e.g. request["position"] -> [123.4, 234.5, 0.0] on subtask_move)

If your subtask-process is successful, please set response.message to "Success",
otherwise, set it to "Abort" if the process fails.

And return response.

### [optional] init_argument(self) -> dict

If your subtask requires an argument, please override it.
Return a dictionary with key as the task's argument and value as the default value.

### [optional] cancel_service_callback(self)

Callback that occurs when a subtask is canceled.

## subtask_nodes.py
[source code](https://github.com/irvs/ros2_tms/blob/master/tms_ts/tms_ts_subtask_project/tms_ts_subtask/subtask_nodes.py)

| ros2-tms ID | name | args | description |
| --- | --- | --- | --- |
| 9001 | subtask_move | {"position": [x,y,z], "orientation": [x,y,z,w]}| navigate Double2(cf. [tms_rc_double](https://github.com/irvs/ros2_tms/tree/master/tms_rc/tms_rc_double_project)) to Position[x,y], Orientation[x,y,z,w] |
| 9300 | subtask_speaker_announce | {"announce": (Japanese text to announce -> str)} | announce (announce) on speaker(cf. [tms_ur_speaker](https://github.com/irvs/ros2_tms/tree/master/tms_ur/tms_ur_speaker_project)) |
| 9900 | subtask_wait | {"wait_sec": (seconds -> int)}　| wait for (wait_sec) seconds. |

## subtask_nodes_bed.py
This script contains the various SubtaskNode of tms_rc_bed. (cf. [tms_rc_bed](https://github.com/irvs/ros2_tms/tree/master/tms_rc/tms_rc_bed))

[source code](https://github.com/irvs/ros2_tms/blob/master/tms_ts/tms_ts_subtask_project/tms_ts_subtask/subtask_nodes_bed.py)

| ros2-tms ID | name | args | description |
| --- | --- | --- | --- |
| 9100 | subtask_bed_link_up | {"sec": (operating time(seconds) -> float)} |  put the bed in the upright position.|
| 9101 | subtask_bed_link_down | {"sec": (operating time(seconds) -> float)} |  put the bed down. |
| 9102 | subtask_bed_head_up | {"sec": (operating time(seconds) -> float)} | raise the top half of the bed. |
| 9103 | subtask_bed_head_down | {"sec": (operating time(seconds) -> float)} | lower the top half of the bed. |
| 9104 | subtask_bed_foot_up | {"sec": (operating time(seconds) -> float)} | raise the bottom half of the bed. |
| 9105 | subtask_bed_foot_down | {"sec": (operating time(seconds) -> float)} | lower the bottom half of the bed. |
| 9106 | subtask_bed_height_up | {"sec": (operating time(seconds) -> float)} | raise the height of the bed. |
| 9107 | subtask_bed_height_down | {"sec": (operating time(seconds) -> float)} | lower the height of the bed.  |

## subtask_nodes_roomlight.py
This script contains 2 SubtaskNode to control BigSensorBox roomlights.

[source code](https://github.com/irvs/ros2_tms/blob/master/tms_ts/tms_ts_subtask_project/tms_ts_subtask/subtask_nodes_roomlight.py)

| ros2-tms ID | name | args | description |
| --- | --- | --- | --- |
| 9200 | subtask_roomlight_on | None |  Turn on the light. |
| 9201 | subtask_roomlight_off | None | Turn off the light. |
