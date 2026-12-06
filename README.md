

## Current Tirrex configuration

```bash
ros2 launch tirrex_husky husky.launch.py mode:=simulation_gazebo
```

This demo uses `tirrex_core`, the `clearpath_robotics/husky` base configuration,
and launch profiles for the joystick, Drotek F9P GPS and Xsens MTi IMU. The LMS151
lidar remains disabled in `config/robot/devices.yaml`.

Sensor positions and connection settings are retained. The F9P uses a single
antenna and the `MAGC` NTRIP mountpoint. `simulation.yaml` selects the world for
Gazebo or Gazebo Classic and places the `husky` entity at the world origin.
