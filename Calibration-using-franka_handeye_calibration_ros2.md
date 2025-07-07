Calibration Using Franka_hand_eye_calibration2

In one terminal launch the moveit node by running:
```bash
ros2 launch franka_fr3_moveit_config moveit.launch.py robot_ip:='172.16.0.2'
```

In the other terminal run the hand_eye_calibration
```bash
ros2 launch franka_handeye_calibration_ros2 calibrate.launch.py 
```

If we are not able to get the aruco poses run:
```bash
ros2 run ros2_aruco aruco_node --ros-args -p image_topic:=/camera/camera/color/image_raw --ros-args -p camera_info_topic:=/camera/camera/color/camera_info
```

Now , a GUI will be displayed to collect calibration data


### Eye to hand

-> Default

### Eye in hand(wrist)

-> change the value in the GUI.