<a id="top"></a>

# linorobot2_hardware: main guide

[linorobot/linorobot2_hardware](https://github.com/linorobot/linorobot2_hardware) builds micro-ROS motor controller firmware for esp32, esp32-s2, esp32-s3 and Raspberry Pi Pico. 

Other esp32 variants (e.g. esp32-c3) are not supported.

### How it works

The micro-ROS controller subscribes to `/cmd_vel`, converts the twist and drives the wheels with PID control. It publishes wheel odometry on `/odom/unfiltered` and IMU readings on `/imu/data`.

On the computer running ROS 2 (robot computer or PC), the EKF fuses `/odom/unfiltered` and `/imu/data` into `/odom`. Robot state, joint state and transforms are published.

### Robot configurations

| Route | Computer | Connection | Microcontroller | Drive |
|---|---|---|---|---|
| [Route 1](#route-1) | Remote PC (no SBC on robot) | Wi-Fi | ESP32 | 2WD |
| [Route 2](#route-2) | Remote PC (no SBC on robot) | Wi-Fi | ESP32 | Mecanum / 4WD |
| [Route 3](#route-3) | On-robot RPi 4/5 or other SBC | Serial | Pico | 2WD |
| [Route 4](#route-4) | On-robot RPi 4/5 or other SBC | Serial | Pico | Mecanum / 4WD |

<a id="common"></a>

## Common reference

|  | Section |
|---|---------|
| 1 | [Recommended workflow](#recommended-workflow) |
| 2 | [Beginner robot](#beginner-robot) |
| 3 | [Motor driver configuration](#motor-driver-configuration) |
| 4 | [Supported sensors](#supported-sensors) |
| 5 | [Wiring rules](#wiring-rules) |
| 6 | [Build rules](#build-rules) |
| 7 | [Test motors and encoders](#test-motors-and-encoders) |
| 8 | [Custom configuration file](#custom-configuration-file) |
| 9 | [Enable the magnetometer](#enable-the-magnetometer) |
| 10 | [Drive the robot](#drive-the-robot) |
| 11 | [Expected rates and checks (after bringup)](#expected-rates-and-checks-after-bringup) |
| 12 | [Test SLAM and navigation with unmodified Nav2](#test-slam-and-navigation-with-unmodified-nav2) |
| 13 | [Linorobot2 SLAM and navigation](#linorobot2-slam-and-navigation) |
| 14 | [Tuning](#tuning) |
| 15 | [Firmware update from upstream](#firmware-update-from-upstream) |
| 16 | [Reset and power USB devices (robot computer routes)](#reset-and-power-usb-devices-robot-computer-routes) |

### Recommended workflow

1. Install the software.
2. Test the micro-ROS agent connection before wiring and building the robot.
3. Connect the IMU and run test_sensors.
4. Connect the micro-ROS agent again and check `/imu/data`.
5. Design the robot and customise the configuration file.
6. Build the robot.
7. Test motors, encoders, sensors and lidar.
8. Launch robot bringup.
9. Move the robot with a keyboard, then a gamepad.
10. Calibrate the magnetometer (if fitted).
11. Launch SLAM and save the map.
12. Launch navigation with the map.

### Beginner robot

Keep the first robot simple, compact (<30cm) and light (<3kg). It needs no high-power motors or battery, and what you learn carries over to larger robots.

- Lidar: Ldlidar LD19. Easy to use, cheap, 4.5kHz sampling. RPLIDAR A1 needs 4.9V or higher on the lidar motor and samples at 8kHz (more processing), so A1/A2 are not suggested for a starter robot.
- Battery: 12.6V 3S Li-ion.
- Motors: 12V 150-200RPM brushed gear motor with hall encoder.

See [Robot Configurations](#robot-configurations)

### Motor driver configuration

Options:

- `USE_GENERIC_2_IN_MOTOR_DRIVER`: 2 direction pins (INA, INB) and 1 PWM (ENABLE) pin
- `USE_GENERIC_1_IN_MOTOR_DRIVER`: 1 direction pin (INA) and 1 PWM (ENABLE) pin
- `USE_BTS7960_MOTOR_DRIVER`: 2 PWM pins (INA, INB)
- `USE_ESC_MOTOR_DRIVER`: 1 ESC servo pin for brushless motors

For brushed DC motors, `USE_BTS7960_MOTOR_DRIVER` is preferred because it uses fewer I/O pins. Most full-bridge drivers work in this mode with PWM/ENABLE pulled high.

Choose the driver by battery voltage, motor current and weight:

- 8.4V 2S Li-ion: L9110 (12V 0.8A), DRV8833 (10.8V, 1A)
- 12.6V 3S Li-ion: TB6612 (15V 1.2A)
- Higher voltage or current: L298N, AT8236, A4950, VNH5019, DRV8871, BTS7960

L298N is bipolar with more heat and loss. Prefer MOSFET drivers such as TB6612 and AT8236.

Brushless motors (e.g. Odrive) are more powerful than the MCU and should connect directly to the robot computer, with no micro-ROS controller.

### Supported sensors

- IMU: GY85, MPU6050 (GY521), MPU9150, MPU9250, QMI8658
- Magnetometer: HMC5883L, AK8963, AK8975, AK09918, QMC5883L
- Encoder: PCNT (esp32 hardware counter), PIO (pico), interrupt (teensy)
- Battery: on-chip ADC, INA219
- Ultrasonic: HC-SR04
- Lidar forwarder (esp32 wifi): LD19 / LD06 / STL27L

A resistor-divider battery monitor on the ADC helps diagnose motor and battery faults. Voltage sags when motors start; a large drop suggests a system problem.

### Wiring rules

- Most sensor modules have an on-board LM1117 5V to 3.3V LDO, some do not. If the module has one, connect VCC to 5V. If not, connect VCC to 3.3V.
- Motor and encoder 6-pin headers differ between motors and controller PCBs. Check before wiring. Seen layouts:
  - M+ M- GND VCC A B
  - M- VCC A B GND M+
  - M- VCC GND B A M+
- Most hall encoders work at 3.3V. Some output 5V logic. esp32 and pico I/O are not 5V tolerant, so use a level shifter.
- IMU and magnetometer are directional. Mount them correctly. If mounted differently (e.g. upside down), edit the imu link in the URDF.
- Some IMUs self-calibrate at power-on and must be still. Bad self-calibration causes fake rotation or shifting in the laser scan.
- MPU9250 or MPU9150: connect EDA to SDA and ECL to SCL to reach the magnetometer. Identify by I2C address:
  - MPU6050: no mag, 0x68
  - MPU9150 = MPU6050 + AK8975: 0x68 + 0x0c
  - MPU6500: no mag, 0x68
  - MPU9250 = MPU6500 + AK8963: 0x68 + 0x0c
  MPU9250, MPU6500 and MPU9150 modules look identical. Check the chip marking, some have no magnetometer.
- If the IMU is not detected, the firmware stops and flashes the LED 3 times.

*I2C pull-ups (important)*

esp32, pico and teensy need external 2K pull-ups on SDA and SCL to the board's 3.3V, because I2C can be assigned to other pins and the modules have no built-in pull-up.

    SDA -- 2K -- 3V3
    SCL -- 2K -- 3V3

Most I2C modules already have 10K pull-ups. With more than three sensors on a bus, adjust some of them. [Calculation guide](https://www.ti.com/lit/an/slva689/slva689.pdf).

### Build rules

1. Do not power motor drivers or encoders from the MCU 3.3V output. Use a step-down converter or LDO. MCU I/O is not tolerant above 3.3V, so use a level shifter for other logic levels.
2. Add 220-470uF low-ESR capacitors on every power line. Put the motor-power ones next to the motor drivers.
3. Mount the magnetometer as far as possible from motors, lidar and battery, on a plastic mount.
4. Power motors from the battery, not a regulator. If battery voltage exceeds the motor rating (e.g. 24V battery, 12V motors), halve `PWM_MAX` in the configuration file.

Robot orientation:

    -------------FRONT-------------
    WHEEL1 WHEEL2 (2WD)
    WHEEL3 WHEEL4 (4WD)
    --------------BACK--------------

### Test motors and encoders

**Raise the robot so the wheels do not touch the ground.**

`test_motors` spins the motors forward and back every 10 seconds, one by one, then shows linear velocity, angular velocity and distance to full stop. Check direction, and check the encoder speed is the motor's maximum. Calibrate RPM with a digital tachometer and adjust `COUNTS_PER_REV1..4`. It includes `firmware/platformio.ini`, so no edits are needed for a custom configuration.

    cd linorobot2_hardware/test_motors
    pio run -e <env> -t upload
    pio device monitor -e <env>

Example stop distance at ~0.46 m/s: 0.014 m with `USE_SHORT_BRAKE`, 0.135 m without. Without short brake the robot may collide, which can be dangerous. Short brake (slow decay) also gives better speed control. See [current decay mode](https://learn.adafruit.com/improve-brushed-dc-motor-performance/current-decay-mode).

*Full-load test (test_acc)*

Finds maximum velocity and acceleration on the ground under full load. **Leave enough space.** The robot goes forward, back, then spins both ways, twice each, at full, 1/2 and 1/4 power for one second each. Use the results to set the NAV2 `velocity_smoother` limits. A large battery voltage drop suggests a battery or wiring problem.

    cd linorobot2_hardware/test_acc
    pio run -e <env> -t upload
    pio device monitor -e <env>

### Custom configuration file

Make one per robot to limit merge conflicts with upstream.

1. Copy an example from `config/custom/` to `config/custom/myrobot_config.h`.
2. Add an entry to `config/config.h` between the user barriers.
3. Add an entry at the end of `firmware/platformio.ini`, below the user barrier.
4. Configure the URDF and velocity smoother in the linorobot2 workspace.

Example, copied from `esp32_config.h`:

    cd linorobot2_hardware
    cp config/custom/esp32_config.h config/custom/myrobot_config.h

Change only the IMU setting first (uncomment e.g. `#define USE_MPU6050_IMU`), then update the rest after a test build.

`config/custom/myrobot_config.h`:

    #ifndef MYROBOT_CONFIG_H
    #define MYROBOT_CONFIG_H
    ...
    #define USE_MPU6050_IMU
    ...
    #define DEVICE_HOSTNAME "myrobot"
    ...
    #define NODE_NAME "myrobot"
    // #define TOPIC_PREFIX "myrobot/"
    ...
    #endif

`config/config.h`:

    // add user configurations below this line
    #ifdef USE_MYROBOT_CONFIG
        #include "custom/myrobot_config.h"
    #endif
    // add user configurations above this line

`firmware/platformio.ini`:

    ; add user configurations below this line
    [env:myrobot]
    platform = espressif32
    ...
    build_flags =
        -I ../config
        -D __PGMSPACE_H_
        -D USE_MYROBOT_CONFIG

Build, then commit:

    cd linorobot2_hardware/firmware
    pio run -e myrobot
    git add ../config/custom/myrobot_config.h
    git add .
    git commit -m "create myrobot initial configuration"

For a pico, copy `pico_config.h` and use a pico platform block instead of `espressif32`. After a successful build, update robot size, wheels, motors, drivers, sensors and pins, then commit.

### Enable the magnetometer

Add `madgwick:=true` to bringup. The IMU topic becomes `imu/data_raw`, and the Madgwick filter (imu_tools) fuses `imu/data_raw` and `imu/mag` into `imu/data`. The default EKF uses only `vyaw` from the IMU, so edit `linorobot2_ws/src/linorobot2/linorobot2_base/config/ekf.yaml`:

    odom0: odom/unfiltered
    odom0_config: [false, false, false,
                   false, false, false,
                   true, true, false,
                   false, false, true,
                   false, false, false]

    imu0: imu/data
    imu0_config: [false, false, false,
                  false, false, true,
                  false, false, false,
                  false, false, true,
                  true, true, false]

Then:

    cd linorobot2_ws
    colcon build --symlink-install
    ros2 launch linorobot2_bringup bringup.launch.py madgwick:=true orientation_stddev:=0.01

Calibrate both IMU and magnetometer, otherwise the pose rotates. Check `/imu/data_raw` first, then `/imu/mag` (expect within about +/-0.00005 T), then the filtered `/imu/data`.

*Magnetometer calibration*

Calibrate on the finished robot with connectors, battery and motors in place. The robot rotates slowly for 60 seconds.

    sudo apt-get install -y ros-$ROS_DISTRO-robot-calibration
    rm -rf /tmp/magnetometer_calibration.bag
    ros2 run robot_calibration magnetometer_calibration

Copy the resulting bias into the configuration file, then rebuild and upload:

    #define MAG_BIAS { -7.94713e-06, 3.49388e-05, -5.40286e-05 }

(Values shown are an example. Use your own.)

### Drive the robot

Keyboard:

    ros2 run teleop_twist_keyboard teleop_twist_keyboard

Press `i` to move forward. Hold shift for holonomic (strafing) keys, relevant to mecanum only.

Gamepad ([teleop_twist_joy](https://github.com/ros2/teleop_twist_joy)). Check button mapping with jstest-gtk:

    sudo usermod -aG input ubuntu
    sudo apt install -y jstest-gtk
    ros2 launch teleop_twist_joy teleop-launch.py joy_config:='atk3'   # Switch pad, hold B
    ros2 launch teleop_twist_joy teleop-launch.py joy_config:='xbox'   # Xbox pad
    ros2 topic echo /joy
    ros2 topic echo /cmd_vel

### Expected rates and checks 
(after bringup)

Rates: `/imu/data` ~50, `/odom` ~50, `/joint_states` ~10, `/scan` ~10 (lidar dependent).

    ros2 topic hz /imu/data

- `/imu/data`: linear_acceleration close to 0, 0, 9.8 at rest, angular_velocity all zero.
- `/odom`: orientation close to 0, 0, 0, 1 at rest, position and twist zero. It changes when the robot moves.
- `/joint_states`: lists the wheel joints (`left_wheel_joint`, `right_wheel_joint` on 2WD). Positions do not change, and wheels do not turn in RVIZ on the real robot (not implemented).

Bringup pauses at "Waiting for robot_description" until navigation sets the initial pose.

### Test SLAM and navigation with unmodified Nav2

Smoke test that the lower levels work before tuning. Bring up the robot first, then in separate terminals:

    ros2 launch nav2_bringup navigation_launch.py
    ros2 launch slam_toolbox online_async_launch.py
    ros2 run rviz2 rviz2 -d $(ros2 pkg prefix nav2_bringup)/share/nav2_bringup/rviz/nav2_default_view.rviz

Laser data should appear in the local costmap. Save the map:

    ros2 run nav2_map_server map_saver_cli -f <map_name> --ros-args -p save_map_timeout:=10000.

Test navigation with the saved map ([tutorial](https://docs.nav2.org/tutorials/docs/navigation2_on_real_turtlebot3.html#launch-nav2), turtlebot-specific in places):

    ros2 launch nav2_bringup bringup_launch.py use_sim_time:=False autostart:=True map:=/path/to/your-map.yaml

Start rviz first if it does not come up properly. Set the 2D pose, then a goal.

### Linorobot2 SLAM and navigation

    ros2 launch linorobot2_navigation slam.launch.py
    ros2 launch linorobot2_navigation slam.launch.py rviz:=true     # with rviz

Drive slowly. Fast driving or turning can lose lidar localisation and damage the map. Save:

    cd linorobot2/linorobot2_navigation/maps
    ros2 run nav2_map_server map_saver_cli -f <map_name> --ros-args -p save_map_timeout:=10000.

Navigate with the map:

    ros2 launch linorobot2_navigation navigation.launch.py rviz:=true map:=<path_to_map_file>/<map_name>.yaml

### Tuning

Without `colcon build --symlink-install`, rebuild after every change.

#### Nav2 params and velocity smoother

Edit `linorobot2_ws/src/linorobot2/linorobot2_navigation/config/navigation.yaml`. See the [footprint guide](https://docs.nav2.org/setup_guides/footprint/setup_footprint.html#configuring-the-robot-s-footprint). Use the test_acc results for limits. If the robot is heavy (~10kg) or low RPM, lower velocity and acceleration or it may rotate in RVIZ.

2WD / 4WD, Y = 0:

    max_velocity: [0.5, 0.0, 2.5]
    min_velocity: [-0.5, 0.0, -2.5]
    max_accel: [2.5, 0.0, 3.2]
    max_decel: [-2.5, 0.0, -3.2]

Mecanum, Y = X (otherwise it moves like a 2WD):

    max_velocity: [0.5, 0.5, 2.5]
    min_velocity: [-0.5, -0.5, -2.5]
    max_accel: [2.5, 2.5, 3.2]
    max_decel: [-2.5, -2.5, -3.2]

Heavy robot: reduce accel and decel to 1.2 (X, and Y for mecanum) and keep the rest. Then:

    cd linorobot2_ws
    colcon build --symlink-install

#### Laser filter

`linorobot2/linorobot2_bringup/config/laser_filter.yaml`. Default passes all points:

    params:
      lower_angle: -6.283
      upper_angle: 6.283

Some sensors report -pi to +pi, the ld19 reports 0 to 2pi. Echo `/scan` for angle_min and angle_max. To remove points, set `lower_angle` above angle_min and/or `upper_angle` below angle_max.

#### Localisation error

Drive forward and back without turning, and compare scan against map (linear error). Check wheel odometry against wheel speed and diameter. Then turn only (rotation error) and adjust the distance between wheels.

#### Covariance (optional)

    #define ACCEL_COV { 0.01, 0.01, 0.01 }
    #define GYRO_COV { 0.001, 0.001, 0.001 }
    #define ORI_COV { 0.01, 0.01, 0.01 }
    #define MAG_COV { 1e-12, 1e-12, 1e-12 }
    #define POSE_COV { 0.001, 0.001, 0.001, 0.001, 0.001, 0.001 }
    #define TWIST_COV { 0.001, 0.001, 0.001, 0.003, 0.003, 0.003 }

With a magnetometer, adjust orientation covariance with the `orientation_stddev` bringup parameter.

### Firmware update 

    git add . && git commit -m "my changes"
    git fetch
    git rebase origin/jazzy

### Reset and power USB devices 
(robot computer routes)

    usbreset            # lists devices
    usbreset Pico       # reset by product name

Power cycle USB devices with [uhubctl](https://funprojects.blog/2021/04/26/control-usb-powered-devices/). For a rpi power button: [guide](https://embeddedcomputing.com/technology/open-source/development-kits/raspberry-pi-power-up-and-shutdown-with-a-physical-button), then in `/boot/config.txt`:

    dtoverlay=gpio-shutdown,gpio_pin=3,active_low=1,gpio_pull=up,debounce=200


---

<a id="route-1"></a>

## Route 1: no onboard computer, esp32 wifi, 2WD (Waveshare)

[Back to top](#top)

ESP32 talks to a PC over wifi (micro-ROS UDP). The LD19 lidar data is forwarded over UDP. Nav2, SLAM and RVIZ2 run on the PC. Shared material is in [Common reference](#common).

Limits of this route:

- Only LD19 / LD06 / STL27L lidars work. Any other lidar needs a computer on the robot.
- ESP32 wifi transport only. Weak or lossy wifi makes the robot unstable. Lower the control loop rate if so.

### Hardware

| Part | Choice |
|---|---|
| Controller | [Waveshare General Driver for Robots](https://www.waveshare.com/general-driver-for-robots.htm) (esp32) |
| Lidar | LD19, on the board's 4-pin LD19 connector |
| Battery | 12.6V 3S Li-ion |
| Motors | 12V 150-200RPM brushed gear motor with hall encoder |
| Chassis | DIY, or TP200 robot tank chassis (two gear motors with encoders) |
| Robot type | `2wd` |

The board integrates: esp32, TB6612 motor driver, QMI8658 IMU, AK09918 magnetometer, INA219 voltage/current sensor, step-down regulator, serial bus servo controller and the LD19 connector. No external IMU, pull-ups or motor driver are needed.

Docs: [Wiki](https://www.waveshare.com/wiki/General_Driver_for_Robots), [Schematic](https://files.waveshare.com/upload/3/37/General_Driver_for_Robots.pdf).

#### Wiring and pins

- Motors: header H3 = motor1, H4 = motor2. Pins 25 21 17 26 22 23, 12V and GND, TB6612 (PWM, INA, INB). The board's 6-pin header order differs from the motors, so check the pinout before wiring.
- Encoders: pins 34 35 16 27, powered at 5V and GND.
- I2C: SCL 33, SDA 32, 3.3V and GND.
- Battery: INA219.
- Lidar: pin 4. **Add a jumper wire from LIDAR to IO4 on the middle header.**

### Instructions

#### 1. Install tools and firmware

Follow the [tool install guide](https://github.com/hippo5329/micro_ros_arduino_examples_platformio/wiki#install-the-software-tools) and try the publisher example. Then:

    git clone https://github.com/linorobot/linorobot2_hardware.git
    cd linorobot2_hardware/firmware
    pio run -e gendrv_wifi

Firmware can be developed on the PC. After the first USB upload, later updates can go over the air (ArduinoOTA) and debug output goes to a remote syslog server.

#### 2. Configure wifi

Use the `gendrv_wifi` example (`config/custom/gendrv_wifi_config.h`). Set your wifi keys and the PC's IP. The defines match those in `esp32_wifi_config.h`:

    #define AGENT_IP { 192, 168, 1, 100 }
    #define WIFI_AP_LIST {{"WIFI_SSID", "WIFI_PASSWORD"}, {NULL}}
    #define SYSLOG_SERVER { 192, 168, 1, 100 }
    #define LIDAR_SERVER { 192, 168, 1, 100 }

The IP is your PC's (the micro-ROS agent host).

#### 3. Test the agent connection

Upload over USB, then run the agent on the PC:

    cd linorobot2_hardware/firmware
    pio run -e gendrv_wifi -t upload
    ros2 run micro_ros_agent micro_ros_agent udp4 --port 8888

The board joins wifi and the agent shows a session with the board's IP. Upload, `pio device monitor` and a serial agent cannot share the USB port, so run one at a time. Stop the agent with ctrl-C afterwards.

In another terminal:

    ros2 node list
    ros2 node info /<node_name>
    ros2 topic list -t
    ros2 topic hz /imu/data

Expect `/cmd_vel` (subscriber) and `/battery`, `/imu/data`, `/odom/unfiltered` (publishers). `/imu/data` should run close to 50Hz.

#### 4. Check the IMU

The IMU and magnetometer are already configured in `gendrv` and `gendrv_wifi`, so no macro needs uncommenting. With the robot level, `/imu/data` linear_acceleration should be close to 0, 0, 9.8 and angular_velocity zero. Move the robot and confirm the values change.

To use the magnetometer, see "Enable the magnetometer" in [Common reference](#common).

#### 5. Build the robot

Follow "Build rules" in [Common reference](#common). Robot type is `2wd`. Keep the robot compact (<30cm) and light (<3kg) for a first build.

#### 6. Test motors and sensors

Raise the wheels. Run `test_motors`, `test_sensors` and `test_acc` from [Common reference](#common) with `-e gendrv_wifi`. Adjust `COUNTS_PER_REV` to the tachometer reading.

#### 7. Install linorobot2 on the PC

All ROS 2 packages go on the PC. Answer `y` to the prompts:

    cd /tmp
    wget https://github.com/linorobot/linorobot2/raw/jazzy/install.bash
    bash install.bash 2wd ld19
    source ~/.bashrc

#### 8. Set the URDF

Edit `linorobot2_ws/src/linorobot2/linorobot2_description/urdf/2wd_properties.urdf.xacro`. Change only `base_length` and `base_width` to your robot's size.

#### 9. Bring up

    ros2 launch linorobot2_bringup bringup.launch.py micro_ros_transport:=udp4 micro_ros_port:=8888 lidar_transport:=udp_server lidar_server_port:=8889

Or keep the agent running in another terminal and skip launching it:

    ros2 launch linorobot2_bringup bringup.launch.py micro_ros_transport:=none lidar_transport:=udp_server lidar_server_port:=8889

Then check topics and rates as in [Common reference](#common) ("Expected rates and checks").

#### 10. Drive, map, navigate

Keyboard, gamepad, SLAM, navigation, velocity smoother (2WD: Y = 0) and calibration are in [Common reference](#common).

### Reference photo

![Waveshare board](https://github.com/hippo5329/linorobot2_hardware/assets/3335/a252421c-b887-47af-be03-8efd393c1a57)

Sample build: tank robot on Waveshare General Driver esp32 wifi, TP200 chassis and ld19 lidar. [Video](https://www.youtube.com/watch?v=wmI4SzyXW6o).


---

<a id="route-2"></a>

## Route 2: no onboard computer, esp32 wifi, mecanum / 4WD

[Back to top](#top)

ESP32 dev board talks to a PC over wifi (micro-ROS UDP). LD19 lidar data is forwarded over UDP. Nav2, SLAM and RVIZ2 run on the PC. Shared material is in [Common reference](#common).

Limits of this route:

- Only LD19 / LD06 / STL27L lidars work. Any other lidar needs a computer on the robot.
- Weak or lossy wifi makes the robot unstable. Lower the control loop rate if so.
- Every example configuration in the source is 2WD. Four-motor support means editing the configuration yourself (see step 2).
- The Waveshare board only has two motor channels, so it does not suit this route.

### Hardware

| Part | Choice |
|---|---|
| Controller | esp32 dev board (esp32, esp32-s2 or esp32-s3; 30 or 38 pin modules are common). An external antenna connector helps range and helps if the board is inside a metal chassis |
| Lidar | LD19 |
| Battery | 12.6V 3S Li-ion |
| Motors | 12V 150-200RPM brushed gear motor with hall encoder (x4) |
| Chassis | MC200 Mecanum chassis (four gear motors with encoders and Mecanum wheels) |
| Motor driver | TB6612 (15V 1.2A), in 2 PWM pin (BTS7960-style) mode |
| IMU | MPU6050 |
| Magnetometer | QMC5883L, optional |
| Robot type | `mecanum` (or `4wd`) |

Note: a TB6612 drives two motors, so four motors need two of them. This is not stated in the source.

Also required: 2K pull-ups on SDA and SCL to 3.3V, a 3.3V step-down or LDO for drivers and encoders, 220-470uF low-ESR capacitors on power lines, and a level shifter for any 5V encoder outputs. See "Wiring rules" and "Build rules" in [Common reference](#common).

#### Pin assignment (esp32)

- Motors: 19 18 16 17 13 12 4 23, 12V and GND, 2 PWM pins (INA, INB) per motor
- Encoders: 35 34 39 36 32 27 26 25, 3.3V and GND
- I2C: SCL 22, SDA 21, 3.3V and GND, 2.2K pull-ups to 3.3V
- Battery ADC: 33, divider 12V-33k-10k-GND (DAC 25 is used only during ADC calibration)
- UART0: TXD 1, RXD 3
- LED: 2
- Lidar: 14
- Free: 5, 15

Wheel numbering: WHEEL1 WHEEL2 at the front, WHEEL3 WHEEL4 at the back.

For a four-motor robot, keep motors 3 and 4 and encoders 3 and 4 on their default pins above. Do **not** set `MOTOR3_*` / `MOTOR4_*` to -1. That is the 2WD setting.

##### esp32-s2 / esp32-s3 alternative

- Motors: 10 11 12 13 14 15 16 17
- Encoders: 4 5 6 7 39 40 41 42
- I2C: SCL 9, SDA 8
- Battery ADC: 1, UART0 TXD 43 RXD 44
- LED: s2 = 18, s3 = 48
- Lidar: 2
- Free on s3: 3 18 21 35 36 37 38 45 46

Boards with two USB connectors: on the s2 use the one marked COM/UART, on the s3 use the one marked USB.

### Instructions

#### 1. Install tools and firmware

Follow the [tool install guide](https://github.com/hippo5329/micro_ros_arduino_examples_platformio/wiki#install-the-software-tools) and try the publisher example. Then:

    git clone https://github.com/linorobot/linorobot2_hardware.git
    cd linorobot2_hardware/firmware
    pio run -e esp32_wifi

Use `esp32s3_wifi` for an s3. Firmware can be developed on the PC. After the first USB upload, updates can go over the air (ArduinoOTA), with debug output to a remote syslog server.

#### 2. Create your configuration

Copy the wifi example and make it a custom configuration (see "Custom configuration file" in [Common reference](#common)):

    cd linorobot2_hardware
    cp config/custom/esp32_wifi_config.h config/custom/myrobot_config.h

Set the wifi keys and the PC's IP:

    #define AGENT_IP { 192, 168, 1, 100 }
    #define WIFI_AP_LIST {{"WIFI_SSID", "WIFI_PASSWORD"}, {NULL}}
    #define SYSLOG_SERVER { 192, 168, 1, 100 }
    #define LIDAR_SERVER { 192, 168, 1, 100 }

Then edit for a four-motor drive: base type (`LINO_BASE`), motor driver (`USE_BTS7960_MOTOR_DRIVER`), all four motors and encoders, `COUNTS_PER_REV1..4`, wheel size and base dimensions. The source does not give the base type values, so read `config/config.h` and the other example configs.

#### 3. Test the agent connection (before wiring the robot)

A bare esp32 module is enough. **Keep the IMU setting commented out.**

    cd linorobot2_hardware/firmware
    pio run -e esp32_wifi -t upload
    ros2 run micro_ros_agent micro_ros_agent udp4 --port 8888

The agent shows a session with the board's IP. Upload, `pio device monitor` and a serial agent share the USB port, so run one at a time. Stop the agent with ctrl-C afterwards.

Check topics on the PC:

    ros2 node list
    ros2 topic list -t
    ros2 topic hz /imu/data

Expect `/cmd_vel` (subscriber) and `/battery`, `/imu/data`, `/odom/unfiltered` (publishers). With no IMU connected the readings are zero. Rate should be close to 50Hz.

#### 4. Connect the IMU and run test_sensors

Uncomment `#define USE_MPU6050_IMU` in your configuration. Connect the MPU6050 (GY521): VCC, GND, SCL to pin 22, SDA to pin 21. Add a 2K pull-up from SCL to 3V3 and from SDA to 3V3. Connect VCC to 5V if the module has an LDO, 3.3V if not.

    cd linorobot2_hardware/test_sensors
    pio run -e myrobot -t upload
    pio device monitor -e myrobot

Output is in x y z order:

    ACC -0.25 -0.32  9.01 GYR  0.00  0.00  0.00 MAG  0.00  0.00  0.00
     BAT  0.10V RANGE  0.00m

Check ACC directions: X front, Y left, Z up. Standing normally, Z is about 9-10 and X, Y are small. Tilt front up 90 degrees: X largest positive. Tilt left side up 90 degrees: Y largest positive. The firmware, test_motors and test_sensors run i2cdetect on reset. An MPU6050 shows at 0x68. Press RESET to see it again. No device listed means the IMU is not detected, so check pins and wiring.

#### 5. Check the agent again

    cd linorobot2_hardware/firmware
    pio run -e myrobot -t upload
    ros2 run micro_ros_agent micro_ros_agent udp4 --port 8888

`/imu/data` linear_acceleration should be near 0, 0, 9.8, and angular_velocity zero. Move the IMU and confirm it changes.

#### 6. Build the robot

Follow "Build rules" in [Common reference](#common). Keep a first robot under 30cm and 3kg. The MC200 is the source's reference chassis for mecanum. Mount the magnetometer (QMC5883L) away from motors, lidar and battery.

#### 7. Test motors and sensors

Raise the wheels. Run `test_motors`, `test_sensors` and `test_acc` from [Common reference](#common) with `-e myrobot`. Check all four motor directions, encoder speed, and adjust `COUNTS_PER_REV1..4`.

#### 8. Install linorobot2 on the PC

All ROS 2 packages go on the PC. Answer `y` to the prompts:

    cd /tmp
    wget https://github.com/linorobot/linorobot2/raw/jazzy/install.bash
    bash install.bash mecanum ld19
    source ~/.bashrc

Use `4wd` instead of `mecanum` for a skid-steer robot.

#### 9. Set the URDF

Edit the xacro for your robot type in `linorobot2_ws/src/linorobot2/linorobot2_description/urdf/`. The source shows `2wd_properties.urdf.xacro`. The mecanum and 4wd files presumably follow the same naming, so confirm in the folder. Change only `base_length` and `base_width`.

#### 10. Bring up

    ros2 launch linorobot2_bringup bringup.launch.py micro_ros_transport:=udp4 micro_ros_port:=8888 lidar_transport:=udp_server lidar_server_port:=8889

Or keep the agent running separately and skip launching it:

    ros2 launch linorobot2_bringup bringup.launch.py micro_ros_transport:=none lidar_transport:=udp_server lidar_server_port:=8889

Check topics and rates as in [Common reference](#common). `/joint_states` lists four wheel joints on this robot.

#### 11. Drive, map, navigate

Keyboard (shift keys strafe), gamepad, SLAM and navigation are in [Common reference](#common).

**Mecanum only:** set the velocity smoother Y limits equal to X, or the robot moves like a 2WD:

    max_velocity: [0.5, 0.5, 2.5]
    min_velocity: [-0.5, -0.5, -2.5]
    max_accel: [2.5, 2.5, 3.2]
    max_decel: [-2.5, -2.5, -3.2]

For 4WD (skid steer), keep Y = 0.

The magnetometer is optional. To use it, see "Enable the magnetometer" and calibration in [Common reference](#common).


---

<a id="route-3"></a>

## Route 3: onboard computer, Pico, 2WD

[Back to top](#top)

A Pico or Pico2 connects by USB to a robot computer (rpi4/5, mini PC) running ROS 2. Transport is micro-ROS serial on `/dev/ttyACM0`. Shared material is in [Common reference](#common).

Why Pico here: it uses the same USB CDC interface as teensy (`/dev/ttyACM0`), so linorobot2 needs no code changes. This works better than the USB serial bridge on esp32 (`/dev/ttyUSB0`), which can also clash with the lidar's `/dev/ttyUSBx`.

Notes:

- rpi 3B and 3B+ (1GB) are too slow and too small to build and run linorobot2.
- The Waveshare board is esp32 based and is not used on this route. The Pico 2WD build is DIY.

### Hardware

| Part | Choice |
|---|---|
| Robot computer | rpi4/5 or mini PC |
| Controller | Pico or Pico2, USB to the robot computer |
| Lidar | LD19 (appears as `/dev/ttyUSB0`) |
| Battery | 12.6V 3S Li-ion |
| Motors | 12V 150-200RPM brushed gear motor with hall encoder |
| Motor driver | TB6612 (15V 1.2A) for 3S, in 2 PWM pin mode |
| Chassis | DIY, or TP200 robot tank chassis (two gear motors with encoders) |
| IMU | MPU6050 (GY521), or another supported IMU |
| Magnetometer | optional |
| Robot type | `2wd` |

Power the Pico from USB. Power the IMU from the Pico's 5V output (VSYS), because the motors are noisy and the IMU is sensitive to power noise. Power motors from the battery, and drivers and encoders from a separate 3.3V step-down or LDO.

#### Pin assignment (pico / pico2)

- Motors: 12 13 14 15 (motors 1 and 2), 12V and GND, 2 PWM pins (INA, INB) per motor. Pins 16 17 18 19 are for motors 3 and 4 and are unused on 2WD.
- Encoders: 6 7 10 11 (motors 1 and 2), 3.3V and GND. Encoder pin pairs must be consecutive. Pins 20 21 2 3 are for encoders 3 and 4 and are unused on 2WD.
- I2C0: SCL 5, SDA 4 (default), 3.3V and GND, 2.2K pull-ups to 3.3V
- Battery ADC: 28, divider 12V-33k-10k-GND
- LED: 25
- Free: 22 26 27, UART0 (TXD 0, RXD 1), UART1 (TXD 8, RXD 9)

`pico_config.h` is already a 2WD example, so the unused motor pins are ready to leave alone. If you want the spare pins as GPIO, set the unused motor and encoder entries to -1:

    #define MOTOR3_ENCODER_A -1
    #define MOTOR3_ENCODER_B -1
    #define MOTOR4_ENCODER_A -1
    #define MOTOR4_ENCODER_B -1

    #ifdef USE_BTS7960_MOTOR_DRIVER
      #define MOTOR3_PWM -1 //DON'T TOUCH THIS! This is just a placeholder
      #define MOTOR3_IN_A -1
      #define MOTOR3_IN_B -1
      #define MOTOR4_PWM -1 //DON'T TOUCH THIS! This is just a placeholder
      #define MOTOR4_IN_A -1
      #define MOTOR4_IN_B -1
    #endif

(The source shows this snippet in the esp32 section. It should apply the same way to the pico configuration.)

### Instructions

#### 1. Install tools and firmware

Follow the [tool install guide](https://github.com/hippo5329/micro_ros_arduino_examples_platformio/wiki#install-the-software-tools) and try the publisher example. Then:

    git clone https://github.com/linorobot/linorobot2_hardware.git
    cd linorobot2_hardware/firmware
    pio run -e pico

Use `-e pico2` for a Pico2 throughout.

#### 2. Test the agent connection (before wiring the robot)

A bare Pico is enough. **Keep the IMU setting commented out.** Upload, `pio device monitor` and the agent share the serial port, so run one at a time.

    cd linorobot2_hardware/firmware
    pio run -e pico -t upload
    ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyACM0

Stop the agent with ctrl-C afterwards. In another terminal:

    ros2 node list
    ros2 node info /pico
    ros2 topic list -t
    ros2 topic hz /imu/data

Expect node `/pico` with subscriber `/cmd_vel` and publishers `/battery`, `/imu/data`, `/odom/unfiltered`. With no IMU connected the readings are zero. Rate should be close to 50Hz.

#### 3. Connect the IMU and run test_sensors

Uncomment your IMU in `config/custom/pico_config.h`, e.g. `#define USE_MPU6050_IMU`.

Wire the MPU6050 (GY521): VCC, GND, SCL, SDA to VSYS (5V), GND, pin 5, pin 4. Add a 2K resistor between SCL and 3V3, and another between SDA and 3V3.

    cd linorobot2_hardware/test_sensors
    pio run -e pico -t upload
    pio device monitor -e pico

Output is in x y z order:

    ACC -0.25 -0.32  9.01 GYR  0.00  0.00  0.00 MAG  0.00  0.00  0.00
     BAT  0.10V RANGE  0.00m

Check ACC directions: X front, Y left, Z up. Standing normally, Z is about 9-10 and X, Y are small. Tilt front up 90 degrees: X largest positive. Tilt left side up 90 degrees: Y largest positive. Shake and rotate the robot to confirm values change.

i2cdetect runs on reset and prints to serial. An MPU6050 shows at 0x68. Press RESET to see it again. No device listed means the IMU is not detected, so check the I2C pins and wiring.

#### 4. Check the agent again

    cd linorobot2_hardware/firmware
    pio run -e pico -t upload
    ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyACM0

`/imu/data` linear_acceleration should be near 0, 0, 9.8, and angular_velocity zero. Move the IMU and confirm it changes.

#### 5. Customise the configuration

Create your own configuration (see "Custom configuration file" in [Common reference](#common)), copying `pico_config.h`. Then set robot size, wheels, motors, driver and `COUNTS_PER_REV1..2`. Commit with git.

#### 6. Build the robot

Follow "Build rules" in [Common reference](#common). Keep a first robot under 30cm and 3kg.

#### 7. Test motors and sensors

Raise the wheels. Run `test_motors`, `test_sensors` and `test_acc` from [Common reference](#common) with your env (`-e pico` or your custom env).

#### 8. Install linorobot2 on the robot computer

Answer `y` to the prompts. This creates `~/linorobot2_ws` and installs the lidar driver:

    cd /tmp
    wget https://github.com/linorobot/linorobot2/raw/jazzy/install.bash
    bash install.bash 2wd ld19
    source ~/.bashrc

Other lidars: `a1`, `a2m12`, `ydlidar`. See [linorobot2](https://github.com/linorobot/linorobot2). Only the serial micro-ROS agent and the serial lidar driver must be on the robot computer. The other packages can be on a remote computer.

#### 9. Set the URDF

Edit `linorobot2_ws/src/linorobot2/linorobot2_description/urdf/2wd_properties.urdf.xacro`. Change only `base_length` and `base_width`.

#### 10. Bring up

Upload the firmware, then launch (Pico on `ttyACM0`, lidar on `ttyUSB0`):

    cd linorobot2_hardware/firmware
    pio run -e pico -t upload
    ros2 launch linorobot2_bringup bringup.launch.py

Expected nodes: `/ekf_filter_node`, `/joint_state_publisher`, `/ld19`, `/pico`, `/robot_state_publisher`. Check topics and rates as in [Common reference](#common).

#### 11. Drive, map, navigate

Keyboard, gamepad, SLAM, navigation, velocity smoother (2WD: Y = 0) and calibration are in [Common reference](#common).

Sample: [Mecanum on rpi5 and pico with ROS 2 obstacle avoidance](https://www.youtube.com/watch?v=m9L75anmx8Q) (Route 4 build).


---

<a id="route-4"></a>

## Route 4: onboard computer, Pico, mecanum / 4WD

[Back to top](#top)

A Pico or Pico2 connects by USB to a robot computer (rpi4/5, mini PC) running ROS 2. Transport is micro-ROS serial on `/dev/ttyACM0`. Shared material is in [Common reference](#common).

Notes:

- rpi 3B and 3B+ (1GB) are too slow and too small to build and run linorobot2.
- `pico_config.h` is a 2WD example. Four-motor support means editing the configuration yourself (step 5).

### Hardware

| Part | Choice |
|---|---|
| Robot computer | rpi4/5 or mini PC |
| Controller | Pico or Pico2, USB to the robot computer |
| Lidar | LD19 (appears as `/dev/ttyUSB0`) |
| Battery | 12.6V 3S Li-ion |
| Motors | 12V 150-200RPM brushed gear motor with hall encoder (x4) |
| Chassis | MC200 Mecanum chassis (four gear motors with encoders and Mecanum wheels) |
| Motor driver | TB6612 (15V 1.2A), in 2 PWM pin mode |
| IMU | MPU6050 |
| Magnetometer | QMC5883L, optional |
| Robot type | `mecanum` (or `4wd`) |

Note: a TB6612 drives two motors, so four motors need two of them. This is not stated in the source.

Power the Pico from USB. Power the IMU from the Pico's 5V output (VSYS), because the motors are noisy and the IMU is sensitive to power noise. Power motors from the battery. Power drivers and encoders from a separate 3.3V step-down or LDO. Add 2K I2C pull-ups and 220-470uF low-ESR capacitors on power lines. Mount the magnetometer away from motors, lidar and battery.

#### Pin assignment (pico / pico2)

- Motors: 12 13 14 15 16 17 18 19, 12V and GND, 2 PWM pins (INA, INB) per motor
- Encoders: 6 7 10 11 20 21 2 3, 3.3V and GND. Encoder pin pairs must be consecutive.
- I2C0: SCL 5, SDA 4 (default), 3.3V and GND, 2.2K pull-ups to 3.3V
- Battery ADC: 28, divider 12V-33k-10k-GND
- LED: 25
- Free: 22 26 27, UART0 (TXD 0, RXD 1), UART1 (TXD 8, RXD 9)

Wheel numbering: WHEEL1 WHEEL2 at the front, WHEEL3 WHEEL4 at the back. Motors 3 and 4 use pins 16-19 and encoders 3 and 4 use pins 20, 21, 2, 3. If your copy of the configuration has these set to -1 (the 2WD setting), restore the pins above.

### Instructions

#### 1. Install tools and firmware

Follow the [tool install guide](https://github.com/hippo5329/micro_ros_arduino_examples_platformio/wiki#install-the-software-tools) and try the publisher example. Then:

    git clone https://github.com/linorobot/linorobot2_hardware.git
    cd linorobot2_hardware/firmware
    pio run -e pico

Use `-e pico2` for a Pico2 throughout.

#### 2. Test the agent connection (before wiring the robot)

A bare Pico is enough. **Keep the IMU setting commented out.** Upload, `pio device monitor` and the agent share the serial port, so run one at a time.

    cd linorobot2_hardware/firmware
    pio run -e pico -t upload
    ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyACM0

Stop the agent with ctrl-C afterwards. In another terminal:

    ros2 node list
    ros2 node info /pico
    ros2 topic list -t
    ros2 topic hz /imu/data

Expect node `/pico` with subscriber `/cmd_vel` and publishers `/battery`, `/imu/data`, `/odom/unfiltered`. With no IMU the readings are zero. Rate should be close to 50Hz.

#### 3. Connect the IMU and run test_sensors

Uncomment `#define USE_MPU6050_IMU` in `config/custom/pico_config.h`.

Wire the MPU6050 (GY521): VCC, GND, SCL, SDA to VSYS (5V), GND, pin 5, pin 4. Add a 2K resistor between SCL and 3V3, and another between SDA and 3V3.

    cd linorobot2_hardware/test_sensors
    pio run -e pico -t upload
    pio device monitor -e pico

Output is in x y z order:

    ACC -0.25 -0.32  9.01 GYR  0.00  0.00  0.00 MAG  0.00  0.00  0.00
     BAT  0.10V RANGE  0.00m

Check ACC directions: X front, Y left, Z up. Standing normally, Z is about 9-10 and X, Y are small. Tilt front up 90 degrees: X largest positive. Tilt left side up 90 degrees: Y largest positive. Shake and rotate the robot to confirm values change.

i2cdetect runs on reset and prints to serial. An MPU6050 shows at 0x68. Press RESET to see it again. No device listed means the IMU is not detected, so check the I2C pins and wiring. Run test_sensors again after adding the magnetometer.

#### 4. Check the agent again

    cd linorobot2_hardware/firmware
    pio run -e pico -t upload
    ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyACM0

`/imu/data` linear_acceleration should be near 0, 0, 9.8, and angular_velocity zero. Move the IMU and confirm it changes.

#### 5. Customise the configuration for four motors

Create your own configuration (see "Custom configuration file" in [Common reference](#common)), copying `pico_config.h`. Then set:

- base type (`LINO_BASE`) for mecanum or 4WD. The source does not give the values, so read `config/config.h` and the other example configs.
- all four motors and encoders, with `COUNTS_PER_REV1..4`
- motor driver (`USE_BTS7960_MOTOR_DRIVER`)
- wheel size and base dimensions

Commit with git.

#### 6. Build the robot

Follow "Build rules" in [Common reference](#common). Keep a first robot under 30cm and 3kg. The MC200 is the source's reference chassis for mecanum.

#### 7. Test motors and sensors

Raise the wheels. Run `test_motors`, `test_sensors` and `test_acc` from [Common reference](#common) with your env. Check all four motor directions and encoder speeds, and adjust `COUNTS_PER_REV1..4`.

#### 8. Install linorobot2 on the robot computer

Answer `y` to the prompts. This creates `~/linorobot2_ws` and installs the lidar driver:

    cd /tmp
    wget https://github.com/linorobot/linorobot2/raw/jazzy/install.bash
    bash install.bash mecanum ld19
    source ~/.bashrc

Use `4wd` instead of `mecanum` for a skid-steer robot. Other lidars: `a1`, `a2m12`, `ydlidar`. See [linorobot2](https://github.com/linorobot/linorobot2). Only the serial micro-ROS agent and the serial lidar driver must be on the robot computer.

#### 9. Set the URDF

Edit the xacro for your robot type in `linorobot2_ws/src/linorobot2/linorobot2_description/urdf/`. The source shows `2wd_properties.urdf.xacro`. The mecanum and 4wd files presumably follow the same naming, so confirm in the folder. Change only `base_length` and `base_width`.

#### 10. Bring up

Upload the firmware, then launch (Pico on `ttyACM0`, lidar on `ttyUSB0`):

    cd linorobot2_hardware/firmware
    pio run -e pico -t upload
    ros2 launch linorobot2_bringup bringup.launch.py

Expected nodes: `/ekf_filter_node`, `/joint_state_publisher`, `/ld19`, `/pico`, `/robot_state_publisher`. Check topics and rates as in [Common reference](#common). `/joint_states` lists four wheel joints on this robot.

#### 11. Drive, map, navigate

Keyboard (shift keys strafe), gamepad, SLAM and navigation are in [Common reference](#common).

**Mecanum only:** set the velocity smoother Y limits equal to X, or the robot moves like a 2WD:

    max_velocity: [0.5, 0.5, 2.5]
    min_velocity: [-0.5, -0.5, -2.5]
    max_accel: [2.5, 2.5, 3.2]
    max_decel: [-2.5, -2.5, -3.2]

For 4WD (skid steer), keep Y = 0. For a heavy robot, reduce accel and decel to 1.2.

The magnetometer is optional. To use it, see "Enable the magnetometer" and calibration in [Common reference](#common).

Sample build: Mecanum robot with rpi5, pico, MC200 chassis and ld19 lidar. [Video](https://www.youtube.com/watch?v=m9L75anmx8Q).
