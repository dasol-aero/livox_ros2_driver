```bash
# livox_ros2_driver (Avia, after Livox-SDK and livox_ros_driver2 for its messages)
mkdir -p ~/ws_livox_ros2_driver/src/
cd ~/ws_livox_ros2_driver/src/
git clone https://github.com/dasol-aero/livox_ros2_driver.git -b dasol/dsfusion
cd ~/ws_livox_ros2_driver/
source ~/ws_livox_ros_driver2/install/setup.bash
colcon build
```

```bash
# time sync report in CustomMsg (xfer_format 1): rsvd = [timestamp type, 1, 0]
# timestamp type (Livox-SDK codes): 0 none, 1 PTP, 3 PPS + GPS, 4 PPS only, 255 changed within the frame
source ~/ws_livox_ros2_driver/install/setup.bash
ros2 topic echo --field rsvd /livox/lidar
```
