# YOLO + 小蓝 Tag 对接

这里是视觉识别算法与控制/规划模块之间的对接入口。算法代码和模型不在本目录
重复维护；本目录只放启动入口、接口约定和联调说明。

## 启动

先启动 Orbbec 相机，并确认存在 `base_link <- camera_color_optical_frame`：

```bash
source /opt/ros/noetic/setup.bash
source ~/catkin_ws/devel/setup.bash
roslaunch grasp_hexapod_control yolo_tag_system.launch
```

覆盖 YOLO 权重：

```bash
roslaunch grasp_hexapod_control yolo_tag_system.launch \
  model_path:=/abs/path/landing_seg.pt \
  front_feature_model_path:=/abs/path/front_feature.pt \
  green_feature_model_path:=/abs/path/top_green.pt \
  output_frame:=base_link device:=cpu
```

## YOLO 输出

- `/hexapod_perception/board_pose` (`geometry_msgs/PoseStamped`)
- `/hexapod_perception/board_position` (`geometry_msgs/PointStamped`)
- `/hexapod_perception/xiaolan_pose` (`geometry_msgs/PoseStamped`)
- `/hexapod_perception/xiaolan_position` (`geometry_msgs/PointStamped`)
- `/hexapod_perception/status` (`std_msgs/String`，JSON)

位置单位为 m，四元数顺序为 ROS 标准 `x,y,z,w`，默认坐标系为 `base_link`。
控制侧使用完整位姿前必须检查 `status` 中对应的 `*_valid` 字段和消息时间戳。

## 小蓝 Tag 输出

统一入口只启动小蓝 Tag 模块，不接入板子 Tag 或验证 Tag。当前小蓝 Tag 配置为
`tag36h11`：左 ID 0、右 ID 5、后 ID 6，黑白码边框边长均为 0.060 m。

- `/tag_detections`：`apriltag_ros/AprilTagDetectionArray` 原始检测
- `/grasp_hexapod/perception/left_angle_deg`、`right_angle_deg`：滤波角度（deg）
- `/grasp_hexapod/perception/side_angle`：含 ID、角色、位姿的 JSON
- `/grasp_hexapod/perception/tag_event`：后 Tag 确认/丢失事件 JSON
- `/grasp_hexapod/navigation/side_scan_request`：请求规划侧扫位姿

侧面角度定义是相机光学坐标系 `+Z` 到 Tag `+X` 的夹角，范围 `[0,180]` deg，
不能直接当作 `base_link` 下的带符号 yaw。Tag 节点只发布感知事件，不直接发
速度、步态、关节或舵机命令。

## 联调检查

```bash
rostopic echo -n 1 /hexapod_perception/status
rostopic echo -n 1 /hexapod_perception/xiaolan_pose
rostopic echo -n 1 /tag_detections
rostopic echo -n 1 /grasp_hexapod/perception/side_angle
```

遮挡目标时，控制侧必须进入安全降级；不得无限期使用缓存位姿。建议联调录制
RGB-D、CameraInfo、YOLO 输出、Tag 输出和 `/tf`，以便复现时间戳和坐标问题。

完整字段、启动参数和 rosbag 命令以本目录内容和
`grasp_hexapod_control/launch/yolo_tag_system.launch` 为准。
