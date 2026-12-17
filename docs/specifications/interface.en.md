# Interface

## Inputs and outputs of the participant submission { #participant-io }

The main inputs and outputs, seen from the participant submission (`aichallenge_submit`). Topics exchanged between nodes inside the submission can be used freely, including those not listed here.

### Inputs

| Topic | Type | Source |
| ----- | ---- | ------ |
| `/sensing/imu/imu_raw` | `sensor_msgs/msg/Imu` | AWSIM / vehicle |
| `/sensing/gnss/nav_sat_fix` | `sensor_msgs/msg/NavSatFix` | AWSIM / vehicle |
| `/sensing/lidar/scan` | `sensor_msgs/msg/LaserScan` | AWSIM / vehicle |
| `/sensing/camera/image_raw` | `sensor_msgs/msg/Image` | AWSIM / vehicle |
| `/vehicle/status/velocity_status` | `autoware_auto_vehicle_msgs/msg/VelocityReport` | AWSIM / vehicle |
| `/vehicle/status/steering_status` | `autoware_auto_vehicle_msgs/msg/SteeringReport` | AWSIM / vehicle |
| `/vehicle/status/gear_status` | `autoware_auto_vehicle_msgs/msg/GearReport` | AWSIM / vehicle |
| `/control/control_mode_selector/control_mode` | `autoware_auto_vehicle_msgs/msg/ControlModeReport` | Control mode selector (current driving mode) |
| `/localization/kinematic_state` | `nav_msgs/msg/Odometry` | `ekf_localizer` (*) |
| `/localization/acceleration` | `geometry_msgs/msg/AccelWithCovarianceStamped` | `twist2accel` (*) |
| `/tf`, `/tf_static` | `tf2_msgs/msg/TFMessage` | `robot_state_publisher` and others (*) |

- (*) Standard Autoware nodes. Their source is not in `aichallenge_submit`: the packages are included in the Autoware image and are started by `reference.launch.xml` of the submission. They can be used as part of the submission. Only the main topics are listed.
- The sensors that can be used depend on the class. Topics made from the data of a sensor that cannot be used are also prohibited. For example, `/localization/kinematic_state` is made from GNSS, so it cannot be used in a class where GNSS is not allowed. Check the competition rules.

### Outputs

| Topic | Type | Destination |
| ----- | ---- | ----------- |
| `/control/control_mode_selector/auto/control_cmd` | `autoware_auto_control_msgs/msg/AckermannControlCommand` | Control mode selector. Sent to the vehicle depending on the driving mode |
| `/control/control_mode_selector/auto/gear_cmd` | `autoware_auto_vehicle_msgs/msg/GearCommand` | Control mode selector. Sent to the vehicle depending on the driving mode, only while the vehicle is stopped |

- **Do not publish directly to `/control/command/control_cmd` or `/control/command/gear_cmd`.** They are the outputs of the control mode selector. Publishing to them directly mixes autonomous and manual commands when switching to manual driving ([control mode selector](#control-mode-selector)).
- **Do not publish to the topics used to switch the driving mode either.** The driving mode is switched with the game controller or the keyboard ([Manual Driving](../development/manual-driving.en.md)). Because the driving mode is used to record manual driving, participant nodes must not publish to `/control/control_mode_selector/control_mode_request` (switching request) or `/control/control_mode_selector/control_mode` (current driving mode). The same applies to `/control/control_mode_selector/manual/control_cmd` and `/control/control_mode_selector/manual/gear_cmd` (manual driving commands).
- The control mode selector has one autonomous input. When several control nodes are used together, merge their commands into one inside the submission before publishing.
- On the real vehicle, `raw_vehicle_cmd_converter`, started by `reference.launch.xml` of the submission, converts the output of the control mode selector into vehicle commands. Manual driving commands also go through this node. Keep this node running when you rewrite the launch files.

### Changes from previous competitions

With the introduction of the control mode selector, the output topics of the control command and the gear command have changed. If you publish to the previous topics, update them.

| Command | Previous | Current |
| ------- | -------- | ------- |
| Control command | `/control/command/control_cmd` | `/control/control_mode_selector/auto/control_cmd` |
| Gear command | `/control/command/gear_cmd` | `/control/control_mode_selector/auto/gear_cmd` |

## List

| Interface    | Name                                 | Type                                                     |
| ------------ | ------------------------------------ | -------------------------------------------------------- |
| Service      | `/control/control_mode_request`      | `autoware_auto_vehicle_msgs/srv/ControlModeCommand`      |
| Publisher    | `/vehicle/status/control_mode`       | `autoware_auto_vehicle_msgs/msg/ControlModeReport`       |
| Subscription | `/control/command/control_cmd`       | `autoware_auto_control_msgs/msg/AckermannControlCommand` |
| Subscription | `/control/command/actuation_cmd`     | `tier4_vehicle_msgs/msg/ActuationCommandStamped`         |
| Publisher    | `/vehicle/status/velocity_status`    | `autoware_auto_vehicle_msgs/msg/VelocityReport`          |
| Publisher    | `/vehicle/status/steering_status`    | `autoware_auto_vehicle_msgs/msg/SteeringReport`          |
| Subscription | `/control/command/gear_cmd`          | `autoware_auto_vehicle_msgs/msg/GearCommand`             |
| Publisher    | `/vehicle/status/gear_status`        | `autoware_auto_vehicle_msgs/msg/GearReport`              |
| Publisher    | `/sensing/gnss/pose_with_covariance` | `geometry_msgs/msg/PoseWithCovarianceStamped`            |
| Publisher    | `/sensing/imu/imu_raw`               | `sensor_msgs/msg/Imu`                                    |
| Publisher    | `/aichallenge/objects`               | `std_msgs/msg/Float64MultiArray`                         |
| Publisher    | `/aichallenge/pitstop/area`          | `std_msgs/msg/Float64MultiArray`                         |
| Publisher    | `/aichallenge/pitstop/condition`     | `std_msgs/msg/Int32`                                     |
| Publisher    | `/aichallenge/pitstop/status`        | `std_msgs/msg/Float32`                                   |

## Control mode selector (switching between manual and autonomous driving) { #control-mode-selector }

`/control/command/control_cmd` and `/control/command/gear_cmd`, which AWSIM and the real vehicle receive, are published by the control mode selector (`control_mode_selector`) provided by the organizers. Depending on the driving mode, it switches whether the autonomous commands or the manual driving commands are sent to the vehicle. The same mechanism is used in the simulation and on the real vehicle.

```mermaid
flowchart LR
    CTRL["Participant control node<br/>(mpc etc.)"] -->|"/control/control_mode_selector/auto/control_cmd<br/>/control/control_mode_selector/auto/gear_cmd"| SEL["control_mode_selector"]
    JOY["Game controller / keyboard"] --> MAN["manual_controller"]
    MAN -->|"/control/control_mode_selector/manual/control_cmd<br/>/control/control_mode_selector/manual/gear_cmd<br/>/control/control_mode_selector/control_mode_request"| SEL
    SEL -->|"/control/command/control_cmd<br/>/control/command/gear_cmd"| VEH["AWSIM / vehicle"]
    SEL -->|"/control/control_mode_selector/control_mode"| MODE["RViz / recording"]
```

**Participant control nodes must publish to `/control/control_mode_selector/auto/control_cmd`.** Publishing directly to `/control/command/control_cmd` mixes autonomous and manual commands when switching to manual driving. The sample control nodes (mpc, pure_pursuit, tiny_lidar_net, pilot_net) are remapped to `auto` in `aichallenge_submit_launch/launch/control/*.launch.xml`. When another publisher exists on `/control/command/control_cmd`, the control mode selector prints a warning starting with `COMMAND CONFLICT:` every second.

| Driving mode | Steering | Acceleration | Gear |
| ------------ | -------- | ------------ | ---- |
| Autonomous (`AUTONOMOUS`) | Autonomous | Autonomous | Autonomous |
| Steer-only autonomous (`AUTONOMOUS_STEER_ONLY`) | Autonomous | Manual | Manual |
| Manual (`MANUAL`) | Manual | Manual | Manual |

The table shows where the commands sent to the vehicle come from. "Autonomous" is the participant control node, and "Manual" is manual driving with the game controller or the keyboard.

- The driving mode is switched with the game controller or the keyboard ([Manual Driving](../development/manual-driving.en.md)). Switching it from participant nodes is prohibited.
- The initial driving mode is autonomous in the simulation and manual on the real vehicle.
- Gear commands are sent to the vehicle only while it is stopped (absolute speed below 0.5 m/s). Gear commands received while moving are dropped and not applied after the vehicle stops.
- The driving mode is published on `/control/control_mode_selector/control_mode` at 20 Hz, and shown in RViz below the speed display.

| Interface    | Name                                                  | Type                                                     |
| ------------ | ----------------------------------------------------- | -------------------------------------------------------- |
| Subscription | `/control/control_mode_selector/auto/control_cmd`     | `autoware_auto_control_msgs/msg/AckermannControlCommand` |
| Subscription | `/control/control_mode_selector/auto/gear_cmd`        | `autoware_auto_vehicle_msgs/msg/GearCommand`             |
| Subscription | `/control/control_mode_selector/manual/control_cmd`   | `autoware_auto_control_msgs/msg/AckermannControlCommand` |
| Subscription | `/control/control_mode_selector/manual/gear_cmd`      | `autoware_auto_vehicle_msgs/msg/GearCommand`             |
| Subscription | `/control/control_mode_selector/control_mode_request` | `autoware_auto_vehicle_msgs/msg/ControlModeReport`       |
| Publisher    | `/control/control_mode_selector/control_mode`         | `autoware_auto_vehicle_msgs/msg/ControlModeReport`       |
| Publisher    | `/control/command/control_cmd`                        | `autoware_auto_control_msgs/msg/AckermannControlCommand` |
| Publisher    | `/control/command/gear_cmd`                           | `autoware_auto_vehicle_msgs/msg/GearCommand`             |

See [Manual Driving](../development/manual-driving.en.md) for how to operate the game controller and the keyboard.

See [docs/spec/control-mode-selector.md](https://github.com/AutomotiveAIChallenge/aichallenge-racingkart/blob/main/docs/spec/control-mode-selector.md) in the repository for details.

### `/control/command/control_cmd`

| Name                                | Description           |
| ----------------------------------- | --------------------- |
| stamp                               | Message timestamp     |
| lateral.stamp                       | Unused                |
| lateral.steering_tire_angle         | Target steering angle |
| lateral.steering_tire_rotation_rate | Unused                |
| longitudinal.stamp                  | Unused                |
| longitudinal.speed                  | Unused                |
| longitudinal.acceleration           | Target acceleration   |
| longitudinal.jerk                   | Unused                |

### `/control/command/actuation_cmd`

| Name                  | Description                      |
| --------------------- | -------------------------------- |
| header.stamp          | Message timestamp                |
| header.frame_id       | Unused                           |
| actuation.accel_cmd   | Accel command value (0.0 to 1.0) |
| actuation.brake_cmd   | Brake command value (0.0 to 1.0) |
| actuation.steer_cmd   | Tire angle command value (rad)   |

### `/vehicle/status/actuation_status`

| Name                  | Description                      |
| --------------------- | -------------------------------- |
| header.stamp          | Data acquisition time            |
| header.frame_id       | Unused                           |
| status.accel_status   | Accel current value (0.0 to 1.0) |
| status.brake_status   | Brake current value (0.0 to 1.0) |
| status.steer_status   | Tire angle current value (rad)   |

### `/vehicle/status/velocity_status`

| Name                  | Description              |
| --------------------- | ------------------------ |
| header.stamp          | Data acquisition time    |
| header.frame_id       | Frame ID (`base_link`)   |
| longitudinal_velocity | Longitudinal velocity    |
| lateral_velocity      | Lateral velocity         |
| heading_rate          | Angular velocity         |

### `/vehicle/status/steering_status`

| Name                | Description           |
| ------------------- | --------------------- |
| stamp               | Data acquisition time |
| steering_tire_angle | Steering angle        |

### `/control/command/gear_cmd`

| Name    | Description          |
| ------- | -------------------- |
| stamp   | Message timestamp    |
| command | Gear type            |

### `/vehicle/status/gear_status`

| Name   | Description           |
| ------ | --------------------- |
| stamp  | Data acquisition time |
| report | Gear type             |

### `/sensing/gnss/pose_with_covariance`

| Name                  | Description                         |
| --------------------- | ----------------------------------- |
| header.stamp          | Data acquisition time               |
| header.frame_id       | Frame ID (`map`)                    |
| pose.pose.position    | Vehicle position (origin of `base_link`) |
| pose.pose.orientation | Unused                              |
| pose.covariance       | Position accuracy                   |

### `/sensing/imu/imu_raw`

| Name                | Description             |
| ------------------- | ----------------------- |
| header.stamp        | Data acquisition time   |
| header.frame_id     | Frame ID (`imu_link`)   |
| orientation         | Orientation             |
| angular_velocity    | Angular velocity        |
| linear_acceleration | Linear acceleration     |

### `/aichallenge/objects`

| Name            | Description               |
| --------------- | ------------------------- |
| data[N * 4 + 0] | X coordinate of Nth object |
| data[N * 4 + 1] | Y coordinate of Nth object |
| data[N * 4 + 2] | Z coordinate of Nth object |
| data[N * 4 + 3] | Radius of Nth object      |

### `/aichallenge/pitstop/area`

| Name    | Description                                   |
| ------- | --------------------------------------------- |
| data[0] | X position of Pit Stop Area                   |
| data[1] | Y position of Pit Stop Area                   |
| data[2] | Z position of Pit Stop Area                   |
| data[3] | X quaternion of Pit Stop Area                 |
| data[4] | Y quaternion of Pit Stop Area                 |
| data[5] | Z quaternion of Pit Stop Area                 |
| data[6] | W quaternion of Pit Stop Area                 |
| data[7] | X size of of Pit Stop Area                    |
| data[8] | Y size of of Pit Stop Area                    |

### `/aichallenge/pitstop/condition`

| Name | Description             |
| ---- | ----------------------- |
| data | Current condition value |

### `/aichallenge/pitstop/status`

| Name | Description                           |
| ---- | ------------------------------------- |
| data | Number of seconds a pit stop is valid |
