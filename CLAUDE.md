# my_bot

A differential-drive robot built by following the Articulated Robotics (Josh Newans) video series.
The goal is to learn by building it up step by step, so explain things and don't jump ahead by
pasting in the finished robot.

**Setup:** ROS 2 Jazzy on Ubuntu 24.04. The videos use older versions (Foxy/Humble, Gazebo Classic).

## Layout

This repo is one ROS package inside a colcon workspace:

```
my_bot_ws/                  <- run colcon build here, never inside my_bot
├── build/ install/ log/    <- generated, safe to delete
└── src/my_bot/             <- this repo
    ├── description/        <- URDF/xacro (robot.urdf.xacro is the main file)
    ├── launch/             <- rsp.launch.py starts robot_state_publisher, launch_sim.launch.py adds Gazebo
    ├── config/             <- settings (empty for now)
    └── worlds/             <- Gazebo worlds
```

## Branches

- `main`: started from the blank template. All work happens here.
- `new_gazebo`: Josh's finished robot for the newer Gazebo, with the package renamed from
  `articubot_one` to `my_bot`. Reference only. Read a file without switching branches:
  `git show new_gazebo:launch/launch_sim.launch.py`

## Build and run

```bash
cd <path to>/my_bot_ws
colcon build --symlink-install
source install/setup.bash
ros2 launch my_bot rsp.launch.py
```

- After editing an existing file, just relaunch. After adding a file, rebuild first.
- See the robot: also run `ros2 run joint_state_publisher_gui joint_state_publisher_gui` and `rviz2`.
  In RViz, set Fixed Frame, then add RobotModel with Description Topic `/robot_description`.
- Run only one `robot_state_publisher` at a time.

Example arm from the URDF video (4 joints, Fixed Frame `world`):

```bash
ros2 run robot_state_publisher robot_state_publisher --ros-args -p robot_description:="$( xacro description/example_robot.urdf.xacro )"
```

## Gotchas

- With the `-p robot_description:=...` command above, a colon followed by a space in a xacro comment
  crashes it, because the value is parsed as YAML.
- `apt install` giving 404s means the package list is stale: run `sudo apt update` first.
- Gazebo Classic isn't available for Jazzy. Where the videos use `gazebo_ros`, use `ros_gz_sim`,
  `ros_gz_bridge` and `gz_ros2_control`. Working versions are on `new_gazebo`.
- Gazebo is heavy: run one heavy job at a time.

## Status

Update this section as things change. Last updated 2027-01-02.

Done:
- Workspace set up; the blank template builds and `rsp.launch.py` runs on Jazzy
- `xacro` and `joint_state_publisher_gui` installed
- Example arm written; joints and transforms checked from the command line
- Real robot modelled in `description/` (chassis, wheels, caster, inertias)
- `ros-jazzy-ros-gz` installed; `launch_sim.launch.py` spawns the robot in Gazebo and bridges `/clock`

Now:
- Working through the Gazebo videos; the robot spawns but can't drive yet

Next:
- Make it drive (drive plugin or `ros2_control`)
- Before the `ros2_control` videos: install `ros-jazzy-gz-ros2-control`, `ros-jazzy-ros2-control`,
  `ros-jazzy-ros2-controllers`, `ros-jazzy-twist-mux` and `ros-jazzy-twist-stamper`
