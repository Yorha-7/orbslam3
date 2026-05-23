# orbslam3 ros package

the repository contains prebuilt files for ubuntu 22.04 and ros2 humble.

## prerequists 

ros camera packages

```bash 
sudo apt install -y \
ros-humble-image-tools \
ros-humble-usb-cam \
ros-humble-rqt-image-view \
ros-humble-cv-bridge
```

## commands

command to run the web cam

```bash
ros2 run image_tools cam2image --ros-args -p video_device:=/dev/video0
```

slam for monocular camera

```bash
ros2 run orbslam3 mono /home/jayesh/orb_slam3_ros2_ws/src/ORB_SLAM3/Vocabulary/ORBvoc.txt ./src/orbslam3_ros2/config/monocular/TUM1.yaml
```

