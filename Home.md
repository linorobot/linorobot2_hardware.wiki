<a id="top"></a>

# linorobot2_hardware: main guide

[linorobot/linorobot2_hardware](https://github.com/linorobot/linorobot2_hardware) builds micro-ROS motor controller firmware for esp32, esp32-s2, esp32-s3 and Raspberry Pi Pico and Pico2. 

Other esp32 variants (e.g. esp32-c3) are not supported.

### How it works

The micro-ROS controller subscribes to `/cmd_vel`, converts the twist and drives the wheels with PID control. It publishes wheel odometry on `/odom/unfiltered` and IMU readings on `/imu/data`.

On the computer running ROS 2 (robot computer or PC), the EKF fuses `/odom/unfiltered` and `/imu/data` into `/odom`. Robot state, joint state and transforms are published, ready for use by the ROS nav2 subsystem.

### Robot configurations

| Computer                             | Connection   | Microcontroller                               | Drive                             |
| ------------------------------------ | ------------ | --------------------------------------------- | --------------------------------- |
| Remote PC (no computer on the robot) | Wi-Fi        | ESP32 (Waveshare General Driver or dev board) | 2WD; mecanum / 4WD on a dev board |
| On-robot RPi 4/5 or other SBC        | Serial (USB) | Pico, Pico2 or ESP32                          | 2WD, mecanum / 4WD                |

All of these use one procedure: [Build and test the robot](#build-and-test-the-robot).

### Contents

- [Before you build](#before-you-build): the workflow and a suggested first robot
- [Build and test the robot](#build-and-test-the-robot): the step-by-step procedure
- Reference:
  - [Hardware](#hardware): motor drivers, sensors, wiring and build guidelines
  - [Motors and encoders](#motors-and-encoders): motor configuration and motor tests
  - [Configuration file and sensors](#configuration-file-and-sensors): custom configuration, magnetometer, covariance, firmware updates
  - [Running the robot](#running-the-robot): driving, checks, SLAM, navigation and tuning
  - [Serial builds](#serial-builds): serial ports and USB devices

## Before you build

### Recommended workflow

Test each layer before adding the next one: the agent connection before any wiring, the IMU before the motors, the motors with the wheels raised before running on the ground, and unmodified Nav2 before tuning. The steps of [Build and test the robot](#build-and-test-the-robot) follow this order:

1. [Install tools and create your configuration](#1-install-tools-and-create-your-configuration)
2. [Test the agent connection](#2-test-the-agent-connection-before-wiring-the-robot) before wiring the robot
3. [Enable the IMU and run test_sensors](#3-enable-the-imu-and-run-test_sensors)
4. [Check the agent again](#4-check-the-agent-again)
5. [Customise the configuration](#5-customise-the-configuration)
6. [Build the robot](#6-build-the-robot)
7. [Test motors and sensors](#7-test-motors-and-sensors)
8. [Install linorobot2](#8-install-linorobot2)
9. [Set the URDF](#9-set-the-urdf)
10. [Bring up](#10-bring-up)
11. [Drive the robot](#11-drive-the-robot)
12. [Map and navigate](#12-map-and-navigate)

### Beginner robot recommendations

Keep the first robot simple, compact (<30cm) and light (<3kg). It needs no high-power motors or battery, and what you learn carries over to larger robots.

- Lidar: Ldlidar LD19. Easy to use, cheap, 4.5kHz sampling. RPLIDAR A1 needs 4.9V or higher on the lidar motor and samples at 8kHz (more processing), so A1/A2 are not suggested for a starter robot.
- Battery: 12.6V 3S Li-ion.
- Motors: 12V 150-200RPM brushed gear motor with hall encoder.

See [Robot Configurations](#robot-configurations)

---

## Build and test the robot

One procedure covers every build. Make three choices, read the hardware notes for your board, then follow the numbered steps. Where a step differs, it has labelled variants: **Wi-Fi** / **Serial** for the connection, **2WD** / **Mecanum/4WD** for the drive, and the board name for board details. The steps are the short path. The reference sections that follow have more detail, example commands and expected output: [Hardware](#hardware), [Motors and encoders](#motors-and-encoders), [Configuration file and sensors](#configuration-file-and-sensors), [Running the robot](#running-the-robot) and [Serial builds](#serial-builds).

### Choose your build

#### Connection

- **Wi-Fi:** no computer on the robot. An ESP32 talks to a PC over wifi (micro-ROS UDP), and LD19 lidar data is forwarded over UDP. Nav2, SLAM and RVIZ2 run on the PC.
  - ESP32 boards only.
  - Only LD19 / LD06 / STL27L lidars work. Any other lidar needs a computer on the robot.
  - Weak or lossy wifi makes the robot unstable. Lower the control loop rate if so.
  - After the first USB upload, firmware updates can go over the air (ArduinoOTA), and debug output can go to a remote syslog server.
- **Serial:** a robot computer (rpi4/5 or mini PC) on the robot runs ROS 2, with the microcontroller plugged into it by USB.
  - rpi 3B and 3B+ (1GB) are too slow and too small to build and run linorobot2.
  - A Pico is always `/dev/ttyACM0`. An ESP32 needs a by-path name, see [Micro-ROS serial port](#micro-ros-serial-port).

#### Board

| Board                                                            | Connection      | Drive    | Config to copy                                                    | Env block to copy (Wi-Fi / Serial)                                                      |
| ---------------------------------------------------------------- | --------------- | -------- | ----------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| [Waveshare General Driver](#waveshare-general-driver-for-robots) | Wi-Fi or Serial | 2WD only | `gendrv_config.h`                                                 | `gendrv_wifi` / `gendrv`                                                                |
| [ESP32 dev board](#esp32-dev-board)                              | Wi-Fi or Serial | any      | `esp32_config.h` (s2: `esp32s2_config.h`, s3: `esp32s3_config.h`) | `esp32_wifi` / `esp32` (s2: `esp32s2_wifi` / `esp32s2`, s3: `esp32s3_wifi` / `esp32s3`) |
| [Pico / Pico2](#pico--pico2)                                     | Serial          | any      | `pico_config.h`                                                   | `pico` (Pico2: `pico2`)                                                                 |

#### Drive

| Drive            | `LINO_BASE`          | Robot type | Reference chassis                                                         |
| ---------------- | -------------------- | ---------- | ------------------------------------------------------------------------- |
| 2WD              | `DIFFERENTIAL_DRIVE` | `2wd`      | DIY, or TP200 robot tank chassis (two gear motors with encoders)          |
| Mecanum          | `MECANUM`            | `mecanum`  | MC200 Mecanum chassis (four gear motors with encoders and Mecanum wheels) |
| 4WD (skid steer) | `SKID_STEER`         | `4wd`      |                                                                           |

The robot type is used by the linorobot2 installer and names the URDF file. Mecanum and 4WD need the [Four motors](#four-motors) notes.

### Suggested parts and pins

| Part                    | Choice                                                                                            |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| Robot computer (Serial) | rpi4/5 or mini PC                                                                                 |
| Lidar                   | LD19                                                                                              |
| Battery                 | 12.6V 3S Li-ion                                                                                   |
| Motors                  | 12V 150-200RPM brushed gear motor with hall encoder (two for 2WD, four for mecanum / 4WD)         |
| Motor driver            | TB6612 (15V 1.2A), in 2 PWM pin mode (`USE_BTS7960_MOTOR_DRIVER`). Built into the Waveshare board |
| IMU                     | MPU6050 (GY521), or another supported IMU. Built into the Waveshare board                         |
| Magnetometer            | optional, e.g. QMC5883L. Built into the Waveshare board                                           |

For the ESP32 dev board and Pico: power motors from the battery, and drivers and encoders from a separate 3.3V step-down or LDO. Power the IMU from the MCU's 5V output, because the motors are noisy and the IMU is sensitive to power noise. Add 2K pull-ups on SDA and SCL to 3.3V, 220-470uF low-ESR capacitors on power lines, and a level shifter for any 5V encoder outputs. On a serial build, power the MCU from the robot computer's USB. See [Wiring guidelines](#wiring-guidelines) and [Build guidelines](#build-guidelines).

#### Waveshare General Driver for Robots

[Waveshare General Driver for Robots](https://www.waveshare.com/general-driver-for-robots.htm) ([Wiki](https://www.waveshare.com/wiki/General_Driver_for_Robots), [Schematic](https://files.waveshare.com/upload/3/37/General_Driver_for_Robots.pdf)). The board integrates: esp32, TB6612 motor driver, QMI8658 IMU, AK09918 magnetometer, INA219 voltage/current sensor, step-down regulator, serial bus servo controller and an LD19 connector. No external IMU, pull-ups or motor driver are needed. It has two motor channels, so it is 2WD only.

- Motors: header H3 = motor1, H4 = motor2. Pins 25 21 17 26 22 23, 12V and GND, TB6612 (PWM, INA, INB). The board's 6-pin header order differs from the motors, so check the pinout before wiring.
- Encoders: pins 34 35 16 27, powered at 5V and GND.
- I2C: SCL 33, SDA 32, 3.3V and GND.
- Battery: INA219.
- Lidar (Wi-Fi): plug the LD19 into the board's 4-pin LD19 connector. **Add a jumper wire from LIDAR to IO4 on the middle header.**
- Lidar (Serial): the `gendrv` env doesn't forward lidar data, so connect the LD19 to the robot computer by USB.

#### ESP32 dev board

esp32, esp32-s2 or esp32-s3. 30 and 38 pin modules are common. An external antenna connector helps wifi range, and helps if the board is inside a metal chassis.

Pin assignment (esp32):

- Motors: 19 18 16 17 (motors 1 and 2), 13 12 4 23 (motors 3 and 4), 12V and GND, 2 PWM pins (INA, INB) per motor
- Encoders: 35 34 39 36 (motors 1 and 2), 32 27 26 25 (motors 3 and 4), 3.3V and GND
- I2C: SCL 22, SDA 21, 3.3V and GND, 2.2K pull-ups to 3.3V
- Battery ADC: 33, divider 12V-33k-10k-GND (DAC 25 is used only during ADC calibration)
- UART0: TXD 1, RXD 3
- LED: 2
- Lidar: 14
- Free: 5, 15

esp32-s2 / esp32-s3:

- Motors: 10 11 12 13 14 15 16 17
- Encoders: 4 5 6 7 39 40 41 42
- I2C: SCL 9, SDA 8
- Battery ADC: 1, UART0 TXD 43 RXD 44
- LED: s2 = 18, s3 = 48
- Lidar: 2
- Free on s3: 3 18 21 35 36 37 38 45 46

Boards with two USB connectors: on the s2 use the one marked COM/UART, on the s3 use the one marked USB.

#### Pico / Pico2

The IMU is powered from VSYS (5V).

- Motors: 12 13 14 15 (motors 1 and 2), 16 17 18 19 (motors 3 and 4), 12V and GND, 2 PWM pins (INA, INB) per motor
- Encoders: 6 7 10 11 (motors 1 and 2), 20 21 2 3 (motors 3 and 4), 3.3V and GND. Encoder pin pairs must be consecutive.
- I2C0: SCL 5, SDA 4 (default), 3.3V and GND, 2.2K pull-ups to 3.3V
- Battery ADC: 28, divider 12V-33k-10k-GND
- LED: 25
- Free: 22 26 27, UART0 (TXD 0, RXD 1), UART1 (TXD 8, RXD 9)

#### Two Motors

On a 2WD robot, motor 3 and 4 pins are unused and can be left alone. To use them as GPIO, set the motor 3 and 4 entries to -1:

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

#### Four motors

Mecanum and 4WD, on the ESP32 dev board or Pico.

- Wheel numbering: WHEEL1 WHEEL2 at the front, WHEEL3 WHEEL4 at the back.
- A TB6612 drives two motors, so four motors need two of them.
- Keep motors 3 and 4 and encoders 3 and 4 on the default pins listed for your board. Do **not** set `MOTOR3_*` / `MOTOR4_*` to -1. That is the 2WD setting.

### Procedure

#### 1. Install tools and create your configuration

Follow the [tool install guide](https://github.com/hippo5329/micro_ros_arduino_examples_platformio/wiki#install-the-software-tools) and try the publisher example. Then clone the firmware and copy the example configuration for your board (see [Board](#board)):

    git clone https://github.com/linorobot/linorobot2_hardware.git
    cd linorobot2_hardware
    cp config/custom/<board>_config.h config/custom/myrobot_config.h

For example, copy `pico_config.h` for a Pico or Pico2, `copy esp32_config.h` for an esp32 dev board, `or gendrv_config.h` for the Waveshare board.

Finish the custom configuration as in [Custom configuration file](#custom-configuration-file): add the `config/config.h` entry, then add an `[env:myrobot]` block to `firmware/platformio.ini`. Make the block by copying the env block for your board and connection from the [Board](#board) table. Rename it, and change `-D USE_<BOARD>_CONFIG` (e.g. `-D USE_PICO_CONFIG`) to `-D USE_MYROBOT_CONFIG`. Keep the other build flags, such as `-D PICO`, `-D PICO2` or the Wi-Fi flags. Don't change anything else yet.

**Wi-Fi:** copy the wifi settings template:

    cp config/custom/wifi_config.h.template config/custom/wifi_config.h

Set your wifi keys and the PC's IP (the micro-ROS agent host). `SYSLOG_SERVER` and `LIDAR_SERVER` are normally the same PC. Git ignores `wifi_config.h`, so your credentials are not committed.

    #define WIFI_AP_LIST {{"WIFI_SSID", "WIFI_PASSWORD"}, {NULL, NULL}}
    #define AGENT_IP { 192, 168, 1, 100 }
    #define SYSLOG_SERVER { 192, 168, 1, 100 }
    #define LIDAR_SERVER { 192, 168, 1, 100 }

**Serial, ESP32:** set `upload_port` and `monitor_port` in `[env:myrobot]` as in [Micro-ROS serial port](#micro-ros-serial-port).

Build:

    cd firmware
    pio run -e myrobot

Every command below uses `-e myrobot`.

#### 2. Test the agent connection (before wiring the robot)

A bare dev board is enough. **Keep the IMU setting commented out.** Note: Firmware upload, `pio device monitor` and a serial agent share the USB port, so run one at a time.

    cd linorobot2_hardware/firmware
    pio run -e myrobot -t upload

Then start the agent:

- **Wi-Fi** (on the PC). The board joins wifi and the agent shows a session with the board's IP:
  
      ros2 run micro_ros_agent micro_ros_agent udp4 --port 8888

- **Serial, Pico:**
  
      ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyACM0

- **Serial, ESP32** (see [Micro-ROS serial port](#micro-ros-serial-port)):
  
      ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/serial/by-path/<esp32> --baudrate 921600

Stop the agent with ctrl-C afterwards. In another terminal:

    ros2 node list
    ros2 node info /<node_name>
    ros2 topic list -t
    ros2 topic hz /imu/data

The node name is `NODE_NAME` in your configuration (`gendrv`, `esp32`, `pico` or `pico2` unless you changed it). Expect that node with subscriber `/cmd_vel` and publishers `/battery`, `/imu/data`, `/odom/unfiltered`. With no IMU enabled the readings are zero. Rate should be close to 50Hz.

#### 3. Enable the IMU and run test_sensors

Uncomment your IMU in `config/custom/myrobot_config.h`:

- **Waveshare:** `#define USE_QMI8658_IMU`. The IMU is on the board, so there is no wiring.

- **ESP32 dev board, Pico:** e.g. `#define USE_MPU6050_IMU`. Wire the MPU6050 (GY521) VCC, GND, SCL, SDA to:
  
  - Pico: VSYS (5V), GND, pin 5, pin 4
  - esp32: 5V, GND, pin 22, pin 21 (s2/s3: pin 9, pin 8)
  
  Add a 2K resistor between SCL and 3V3, and another between SDA and 3V3. Connect VCC to 5V if the module has an LDO, 3.3V if not.

Then:

    cd linorobot2_hardware/test_sensors
    pio run -e myrobot -t upload
    pio device monitor -e myrobot

Output is in x y z order:

    ACC -0.25 -0.32  9.01 GYR  0.00  0.00  0.00 MAG  0.00  0.00  0.00
     BAT  0.10V RANGE  0.00m

Check ACC directions: X front, Y left, Z up. Standing normally, Z is about 9-10 and X, Y are small. Tilt front up 90 degrees: X largest positive. Tilt left side up 90 degrees: Y largest positive. Shake and rotate the robot to confirm values change.

i2cdetect runs on reset and prints to serial. An MPU6050 shows at 0x68. Press RESET to see it again. No device listed means the IMU is not detected, so check the I2C pins and wiring. Run test_sensors again after adding a magnetometer.

#### 4. Check the agent again

    cd linorobot2_hardware/firmware
    pio run -e myrobot -t upload

Start the agent as in step 2. `/imu/data` linear_acceleration should be near 0, 0, 9.8, and angular_velocity zero. Move the IMU and confirm it changes.

#### 5. Customise the configuration

Edit `config/custom/myrobot_config.h`:

- `LINO_BASE` for your drive (see [Drive](#drive))
- robot size, wheels, motors and driver (see [Motor configuration](#motor-configuration))
- **2WD:** `COUNTS_PER_REV1..2`
- **Mecanum/4WD:** all four motors and encoders, with `COUNTS_PER_REV1..4`. See [Four motors](#four-motors).

Commit with git.

#### 6. Build the robot

Follow the [Build guidelines](#build-guidelines). Keep a first robot under 30cm and 3kg. Mount the magnetometer, if fitted, away from motors, lidar and battery.

#### 7. Test motors and sensors

Raise the wheels. Run [test_motors](#test-motors-and-encoders), `test_sensors` (as in step 3) and [test_acc](#full-load-test-test_acc) with `-e myrobot`. Check every motor's direction and encoder speed, and adjust `COUNTS_PER_REV` to the tachometer reading.

#### 8. Install linorobot2

- **Wi-Fi:** install on the PC. All ROS 2 packages go on the PC.
- **Serial:** install on the robot computer. Only the serial micro-ROS agent and the serial lidar driver must be on the robot computer. The other packages can be on a remote computer.

Answer `y` to the prompts. This creates `~/linorobot2_ws` and installs the lidar driver. Use your robot type (`2wd`, `mecanum` or `4wd`):

    cd /tmp
    wget https://github.com/linorobot/linorobot2/raw/jazzy/install.bash
    bash install.bash --base 2wd --laser ld19
    source ~/.bashrc

Other lidars (Serial only): run `bash install.bash --help` for the list, and see [linorobot2](https://github.com/linorobot/linorobot2).

#### 9. Set the URDF

Edit `linorobot2_ws/src/linorobot2/linorobot2_description/urdf/<robot_type>_properties.urdf.xacro` (`2wd`, `mecanum` or `4wd`). Change only `base_length` and `base_width` to your robot's size.

#### 10. Bring up

Upload the firmware, then launch:

    cd linorobot2_hardware/firmware
    pio run -e myrobot -t upload

- **Wi-Fi:**
  
      ros2 launch linorobot2_bringup bringup.launch.py micro_ros_transport:=udp4 micro_ros_port:=8888 lidar_transport:=udp_server lidar_server_port:=8889
  
  Or keep the agent running in another terminal and skip launching it:
  
      ros2 launch linorobot2_bringup bringup.launch.py micro_ros_transport:=none lidar_transport:=udp_server lidar_server_port:=8889

- **Serial, Pico** (Pico on `ttyACM0`, lidar on `ttyUSB0`):
  
      ros2 launch linorobot2_bringup bringup.launch.py

- **Serial, ESP32** (see [Micro-ROS serial port](#micro-ros-serial-port)):
  
      ros2 launch linorobot2_bringup bringup.launch.py base_serial_port:=/dev/serial/by-path/<esp32> lidar_serial_port:=/dev/serial/by-path/<lidar>

Expected nodes: `/ekf_filter_node`, `/joint_state_publisher`, `/ld19`, `/<node_name>`, `/robot_state_publisher`. Check topics and rates as in [Expected rates and checks](#expected-rates-and-checks). **Mecanum/4WD:** `/joint_states` lists four wheel joints.

#### 11. Drive the robot

Drive with the keyboard, then a gamepad, as in [Drive the robot](#drive-the-robot). **Mecanum:** the shift keys strafe.

The magnetometer is optional. To use it, see [Enable the magnetometer](#enable-the-magnetometer) and calibrate it.

#### 12. Map and navigate

Smoke test with [unmodified Nav2](#test-slam-and-navigation-with-unmodified-nav2) first, then map and navigate as in [Linorobot2 SLAM and navigation](#linorobot2-slam-and-navigation).

Set the velocity smoother limits for your drive, as in [Nav2 params and velocity smoother](#nav2-params-and-velocity-smoother). **Mecanum:** set the Y limits equal to X, or the robot moves like a 2WD. **2WD/4WD:** keep Y = 0.

### Sample builds

- Tank robot on Waveshare General Driver esp32 wifi, TP200 chassis and ld19 lidar. [Video](https://www.youtube.com/watch?v=wmI4SzyXW6o).
  
  ![Waveshare board](https://github.com/hippo5329/linorobot2_hardware/assets/3335/a252421c-b887-47af-be03-8efd393c1a57)

- Mecanum robot with rpi5, pico, MC200 chassis and ld19 lidar, with ROS 2 obstacle avoidance. [Video](https://www.youtube.com/watch?v=m9L75anmx8Q).

---

## Hardware

### Motor drivers

Choose the driver by battery voltage, motor current and weight:

- 8.4V 2S Li-ion: L9110 (12V 0.8A), DRV8833 (10.8V, 1A)
- 12.6V 3S Li-ion: TB6612 (15V 1.2A)
- Higher voltage or current: L298N, AT8236, A4950, VNH5019, DRV8871, BTS7960

L298N is bipolar with more heat and loss. Prefer MOSFET drivers such as TB6612 and AT8236.

Brushless motors (e.g. Odrive) are more powerful than the MCU and should connect directly to the robot computer, with no micro-ROS controller.

The firmware setting for each driver type is in [Motor configuration](#motor-configuration).

### Supported sensors

- IMU: GY85, MPU6050 (GY521), MPU9150, MPU9250, QMI8658
- Magnetometer: HMC5883L, AK8963, AK8975, AK09918, QMC5883L
- Encoder: PCNT (esp32 hardware counter), PIO (pico), interrupt (teensy)
- Battery: on-chip ADC, INA219
- Ultrasonic: HC-SR04
- Lidar forwarder (esp32 wifi): LD19 / LD06 / STL27L

A resistor-divider battery monitor on the ADC helps diagnose motor and battery faults. Voltage sags when motors start; a large drop suggests a system problem.

### Wiring guidelines

Items marked **MUST** are requirements. Ignoring them can damage parts or stop the robot working. The rest is advice.

- Most sensor modules have an on-board LM1117 5V to 3.3V LDO, some do not. If the module has one, connect VCC to 5V. If not, connect VCC to 3.3V.
- Motor and encoder 6-pin headers differ between motors and controller PCBs. Check before wiring. Seen layouts:
  - M+ M- GND VCC A B
  - M- VCC A B GND M+
  - M- VCC GND B A M+
- **MUST:** esp32 and pico I/O are not 5V tolerant. Most hall encoders work at 3.3V, but some output 5V logic. Use a level shifter for those.
- **MUST:** mount the IMU and magnetometer in the right orientation, as they are directional. If mounted differently (e.g. upside down), edit the imu link in the URDF.
- **MUST:** keep the robot still at power-on. Some IMUs self-calibrate then, and bad self-calibration causes fake rotation or shifting in the laser scan.
- MPU9250 or MPU9150: connect EDA to SDA and ECL to SCL to reach the magnetometer. Identify by I2C address:
  - MPU6050: no mag, 0x68
  - MPU9150 = MPU6050 + AK8975: 0x68 + 0x0c
  - MPU6500: no mag, 0x68
  - MPU9250 = MPU6500 + AK8963: 0x68 + 0x0c
    MPU9250, MPU6500 and MPU9150 modules look identical. Check the chip marking, some have no magnetometer.
- If the IMU is not detected, the firmware stops and flashes the LED 3 times.

*I2C pull-ups*

**MUST:** esp32, pico and teensy need external 2K pull-ups on SDA and SCL to the board's 3.3V, because I2C can be assigned to other pins and the modules have no built-in pull-up.

    SDA -- 2K -- 3V3
    SCL -- 2K -- 3V3

Most I2C modules already have 10K pull-ups. With more than three sensors on a bus, adjust some of them. [Calculation guide](https://www.ti.com/lit/an/slva689/slva689.pdf).

### Build guidelines

- **MUST:** do not power motor drivers or encoders from the MCU 3.3V output. Use a step-down converter or LDO. MCU I/O is not tolerant above 3.3V, so use a level shifter for other logic levels.
- **MUST:** if battery voltage exceeds the motor rating (e.g. 24V battery, 12V motors), halve `PWM_MAX` in the configuration file.
- Power motors from the battery, not a regulator.
- Add 220-470uF low-ESR capacitors on every power line. Put the motor-power ones next to the motor drivers.
- Mount the magnetometer as far as possible from motors, lidar and battery, on a plastic mount.
- Keep a first robot simple, compact (<30cm) and light (<3kg).

## Motors and encoders

### Motor configuration

These settings in `config/custom/myrobot_config.h` make the motors run. Set them before running `test_motors`.

Base type:

    #define LINO_BASE DIFFERENTIAL_DRIVE       // 2WD and Tracked robot w/ 2 motors
    // #define LINO_BASE SKID_STEER            // 4WD robot
    // #define LINO_BASE MECANUM               // Mecanum drive robot

Motor driver. Uncomment one:

- `USE_GENERIC_2_IN_MOTOR_DRIVER`: 2 direction pins (INA, INB) and 1 PWM (ENABLE) pin
- `USE_GENERIC_1_IN_MOTOR_DRIVER`: 1 direction pin (INA) and 1 PWM (ENABLE) pin
- `USE_BTS7960_MOTOR_DRIVER`: 2 PWM pins (INA, INB)
- `USE_ESC_MOTOR_DRIVER`: 1 ESC servo pin for brushless motors

For brushed DC motors, `USE_BTS7960_MOTOR_DRIVER` is preferred because it uses fewer I/O pins. Most full-bridge drivers work in this mode with PWM/ENABLE pulled high. Each driver type has its own block of `MOTORn_PWM`, `MOTORn_IN_A` and `MOTORn_IN_B` pins, and its own `PWM_MAX`.

Wheel numbering:

    -------------FRONT-------------
    WHEEL1 WHEEL2 (2WD)
    WHEEL3 WHEEL4 (4WD)
    --------------BACK--------------

Robot and motor specs (values are from `esp32_config.h`):

    #define MOTOR_MAX_RPM 150                   // motor's max RPM
    #define MAX_RPM_RATIO 0.85                  // max RPM allowed for each MAX_RPM_ALLOWED = MOTOR_MAX_RPM * MAX_RPM_RATIO
    #define MOTOR_OPERATING_VOLTAGE 12          // motor's operating voltage (used to calculate max RPM)
    #define MOTOR_POWER_MAX_VOLTAGE 12          // max voltage of the motor's power source (used to calculate max RPM)
    #define MOTOR_POWER_MEASURED_VOLTAGE 12     // current voltage reading of the power connected to the motor (used for calibration)
    #define COUNTS_PER_REV1 450                 // wheel1 encoder's no of ticks per rev
    #define COUNTS_PER_REV2 450                 // wheel2 encoder's no of ticks per rev
    #define COUNTS_PER_REV3 450                 // wheel3 encoder's no of ticks per rev
    #define COUNTS_PER_REV4 450                 // wheel4 encoder's no of ticks per rev
    #define WHEEL_DIAMETER 0.0560               // wheel's diameter in meters
    #define LR_WHEELS_DISTANCE 0.224            // distance between left and right wheels

If a motor turns the wrong way, set its `MOTORn_INV` to `true`. If an encoder counts the wrong way, set its `MOTORn_ENCODER_INV` to `true`.

`USE_SHORT_BRAKE` is defined by default, and gives a much shorter stopping distance (see below). The PID constants are `K_P`, `K_I` and `K_D`.

### Test motors and encoders

**Raise the robot so the wheels do not touch the ground.**

`test_motors` spins the motors forward and back every 10 seconds, one by one, then shows linear velocity, angular velocity and distance to full stop. Check direction, and check the encoder speed is the motor's maximum. Calibrate RPM with a digital tachometer and adjust `COUNTS_PER_REV1..4`. It includes `firmware/platformio.ini`, so no edits are needed for a custom configuration.

    cd linorobot2_hardware/test_motors
    pio run -e myrobot -t upload
    pio device monitor -e myrobot

Example stop distance at ~0.46 m/s: 0.014 m with `USE_SHORT_BRAKE`, 0.135 m without. Without short brake the robot may collide, which can be dangerous. Short brake (slow decay) also gives better speed control. See [current decay mode](https://learn.adafruit.com/improve-brushed-dc-motor-performance/current-decay-mode).

### Full-load test (test_acc)

Finds maximum velocity and acceleration on the ground under full load. **Leave enough space.** The robot goes forward, back, then spins both ways, twice each, at full, 1/2 and 1/4 power for one second each. Use the results to set the NAV2 `velocity_smoother` limits. A large battery voltage drop suggests a battery or wiring problem.

    cd linorobot2_hardware/test_acc
    pio run -e myrobot -t upload
    pio device monitor -e myrobot

## Configuration file and sensors

### Custom configuration file

Make one per robot to limit merge conflicts with upstream.

1. Copy an example from `config/custom/` to `config/custom/myrobot_config.h`.
2. Add an entry to `config/config.h` between the user barriers.
3. Add an entry at the end of `firmware/platformio.ini`, below the user barrier. Copy the existing env block for your board and connection, rename it `[env:myrobot]`, and change `-D USE_<BOARD>_CONFIG` to `-D USE_MYROBOT_CONFIG`.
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

**Wi-Fi:** wifi keys and the PC's IP go in `config/custom/wifi_config.h`, copied from `wifi_config.h.template`. The example configurations include it when it exists. Git ignores it, so your credentials are not committed.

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

### Covariance

Optional. The defaults in the configuration file:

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

## Running the robot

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

After bringup:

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

## Serial builds

These sections apply when the microcontroller is plugged into a robot computer by USB.

### Micro-ROS serial port

The micro-ROS agent on the robot computer needs a device name for the microcontroller that stays the same across reboots and replugging.

**Pico / Pico2: use `/dev/ttyACM0`.** The Pico's USB is a native CDC device, so it appears as `/dev/ttyACM*`. USB-serial adapters, such as the lidar's, appear as `/dev/ttyUSB*`. With one Pico on the robot it is always `ttyACM0`. This is the default in the `pico` / `pico2` envs and in `bringup.launch.py`, so nothing needs setting. The baud rate doesn't matter over CDC.

**ESP32: use a `/dev/serial/by-path/` name.** The ESP32 board's USB-serial bridge (CP2102 or CH340) appears as `/dev/ttyUSBn`, and so does the LD19's adapter. Which one gets `ttyUSB0` depends on which enumerates first, so they can swap between boots. A by-path name is fixed by the physical USB port the device is plugged into, so it stays the same as long as the cable stays in the same port. (`/dev/serial/by-id/` names come from the adapter's vendor, model and serial number. Many boards and lidars use the same bridge chips, and CH340s have no serial number, so by-id names are not reliably unique.)

Find the paths:

1. Choose a USB port on the robot computer for the ESP32 and one for the lidar, and label them. Always use the same ports.

2. Plug in only the ESP32, then list the by-path names:
   
        ls -l /dev/serial/by-path/
   
    The output is one link per device, in this form. The ESP32 is the only entry:
   
        platform-<controller>-usb-<port>-port0 -> ../../ttyUSB0

3. Plug the lidar into its port and run `ls -l /dev/serial/by-path/` again. The new entry is the lidar.

Moving a device to a different port, or adding a USB hub, changes its path. If the device is missing or the path changes, repeat these steps.

Use the full path (written here as `/dev/serial/by-path/<esp32>` and `/dev/serial/by-path/<lidar>`) everywhere the ESP32 port appears:

- **PlatformIO:** in `[env:myrobot]` in `firmware/platformio.ini`, set `upload_port` and `monitor_port` to `/dev/serial/by-path/<esp32>`. The `[env:esp32]` block it was copied from sets them to `/dev/ttyUSB0`.

- **micro-ROS agent:** give the baud rate too. It must match `BAUDRATE` in your configuration (921600 in `esp32_config.h`):
  
      ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/serial/by-path/<esp32> --baudrate 921600

- **Bringup:** set both ports. `base_serial_port` goes to the micro-ROS agent, which `default_robot.launch.py` starts at 921600. `lidar_serial_port` is used by the `ld06`, `ld19` and `stl27l` drivers in `lasers.launch.py`:
  
      ros2 launch linorobot2_bringup bringup.launch.py base_serial_port:=/dev/serial/by-path/<esp32> lidar_serial_port:=/dev/serial/by-path/<lidar>

### Reset and power USB devices

    usbreset            # lists devices
    usbreset Pico       # reset by product name

Power cycle USB devices with [uhubctl](https://funprojects.blog/2021/04/26/control-usb-powered-devices/). For a rpi power button: [guide](https://embeddedcomputing.com/technology/open-source/development-kits/raspberry-pi-power-up-and-shutdown-with-a-physical-button), then in `/boot/config.txt`:

    dtoverlay=gpio-shutdown,gpio_pin=3,active_low=1,gpio_pull=up,debounce=200
