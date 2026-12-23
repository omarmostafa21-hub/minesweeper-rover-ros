# 6WD Minesweeper Rover: ROS & Embedded Control System

<img src="docs/photos/01-rover.jpg" width="430" alt="The rover at the competition">

An autonomous and teleoperated 6WD minesweeper rover built on ROS Noetic. An Arduino Mega 2560 runs the hardware layer (Cytron motor drivers, six wheel encoders, MPU-6500 IMU) and talks to ROS over `rosserial`; the ROS side handles odometry, mine mapping and a live 19x19 arena view.

Built for the Minesweepers competition arena. The rover won the **Best Innovative Award** at the competition, as team Al-Siddiq HTI.

I wrote the software: the ROS nodes that read the wheel encoders and the IMU and turn them into odometry, the 19x19 arena view, the mine mapping, and the PS4 teleoperation that drives `/cmd_vel`.

## System specifications

| | |
| --- | --- |
| **Chassis** | 6WD rocker-bogie / skid-steer |
| **Wheel diameter** | 0.10 m |
| **Wheel track (base)** | 0.52 m |
| **Motors** | PG45ZY planetary geared DC, 19.2:1 |
| **Motor drivers** | Cytron (PWM + DIR) |
| **Encoders** | 6x magnetic hall-effect, calibrated at 456 ticks/rev |
| **IMU** | MPU-6500 6-DOF, I2C address `0x69` |
| **Controller** | Arduino Mega 2560 over `rosserial`, 57600 baud |

## How it works

- **Low-level motor control**: slew-rate limiting on acceleration so the gearboxes are not shocked and the supply does not sag.
- **Hardware interfacing**: noise-tolerant state-change polling on the encoders, and a timeout-protected I2C read so a stalled IMU cannot deadlock the main loop.
- **Hybrid odometry**: linear displacement comes from fused encoder ticks, heading comes from drift-filtered IMU yaw integration. Skid-steer slip is the reason the two are kept separate instead of using plain differential-drive odometry.
- **Teleoperation**: a PS4 controller mapped to `/cmd_vel`.
- **Arena tracking**: a live matplotlib view of the 19x19 grid showing the rover's position, heading and visited cells, plus mine reports.

## Repository layout

| Path | What it is |
| --- | --- |
| `src/minesweeper_core/` | Main ROS package: nodes, launch files, arena map |
| `src/minesweeper_core/scripts/wheel_odometry.py` | Encoder + IMU odometry, publishes `/odom` and the `odom` → `base_link` transform |
| `src/minesweeper_core/scripts/odometry_node.py` | Odometry from the real robot's six encoders and IMU |
| `src/minesweeper_core/scripts/arena_gui.py` | Live 19x19 arena GUI (position, path, visited cells) |
| `src/minesweeper_core/scripts/grid_map_node.py` | Grid map and mine report node |
| `src/minesweeper_core/scripts/live_grid_map_gui.py` | Interactive grid map GUI used on the real robot |
| `src/minesweeper_core/scripts/teleop_ps4_node.py` | PS4 teleoperation to `/cmd_vel` |
| `src/minesweeper_core/scripts/ps4_bridge_receiver.py` | Receives the PS4 bridge commands (Windows/WSL setup) |
| `src/minesweeper_core/scripts/fake_arduino.py` | Simulated hardware layer for testing without the robot |
| `src/minesweeper_core/launch/` | Launch files: arena GUI, real robot, keyboard teleop, display |
| `src/minesweeper_core/maps/` | Arena map image and mine reports |
| `src/odom_kinematics_calc/` | Velocity calculator: `/joint_states` → linear and angular velocity on `/odom_velocity` |

## Requirements

- Ubuntu 20.04, or WSL2 on Windows, with **ROS Noetic**
- `rosserial`: `sudo apt install ros-noetic-rosserial-arduino ros-noetic-rosserial`
- Python 3 with `numpy` and `matplotlib`
- A PS4 controller over Bluetooth for teleoperation

## Build

```bash
git clone https://github.com/omarmostafa21-hub/minesweeper-rover-ros.git ~/catkin_ws/src/minesweeper-rover-ros
cd ~/catkin_ws
catkin_make
source devel/setup.bash
```

## Run on the real robot

```bash
# 1. Attach the Arduino to WSL2 (from Windows PowerShell)
usbipd attach --wsl --busid <BUSID>

# 2. Serial bridge (inside WSL)
sudo chmod 666 /dev/ttyACM0
rosrun rosserial_python serial_node.py _port:=/dev/ttyACM0 _baud:=57600

# 3. Odometry, mine mapping and the live arena GUI
roslaunch minesweeper_core real_robot_keyboard.launch
```

Teleoperation on its own:

```bash
roslaunch minesweeper_core arena_live.launch
```

## Run without the robot

`fake_arduino.py` publishes synthetic wheel ticks and IMU data on the same topics as the Arduino, so the odometry and GUI can be developed on a laptop:

```bash
rosrun minesweeper_core fake_arduino.py
roslaunch minesweeper_core arena_live.launch
```

## From the competition

| | |
| --- | --- |
| <img src="docs/photos/02-award.jpg" width="320" alt="Best Innovative Award"> | <img src="docs/photos/03-team.jpg" width="440" alt="The team with the rover"> |
| The Best Innovative Award, team Al-Siddiq HTI. | The team with the rover after the run. |
| <img src="docs/photos/04-testing.jpg" width="320" alt="Testing outdoors"> | <img src="docs/photos/team-celebrating.gif" width="440" alt="The team after the award"> |
| Testing the rover outdoors before a run. | The team after the award. |

<img src="docs/photos/05-stage.jpg" width="780" alt="On stage for the Special Awards">

On stage for the Special Awards at the end of the competition.
