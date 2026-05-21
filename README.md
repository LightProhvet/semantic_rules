# semantic_rules

A ROS 2 (Humble) Nav2 costmap plugin that converts semantic object detections into dynamic navigation obstacles using configurable rules. Designed for indoor robot navigation in environments with people and dynamic objects.

## Overview

`semantic_rules` bridges the gap between object detection and navigation by providing a custom Nav2 `costmap_2d` layer. Detected objects are tracked across frames and assigned costmap inflation values based on user-defined semantic rules — allowing the robot to treat different object classes (e.g. people, doors, furniture) with different navigation behaviours.

## Pipeline

```
Camera input
    ↓
YOLOv8 detection        (yolov8_ros)
    ↓
Kalman Filter tracker   (kf_hungarian_tracker — Hungarian algorithm + KF)
    ↓
Detection converter     (semantic_rules — converts tracks to costmap inputs)
    ↓
Semantic layer plugin   (semantic_rules — Nav2 costmap_2d plugin)
    ↓
Nav2 costmap            (dynamic obstacle layer for path planning)
```

## Features

- Custom Nav2 `costmap_2d` layer plugin written in C++
- Python-based rule engine for flexible per-class costmap behaviour
- Circular time buffer for temporal smoothing of detections
- Configurable per-class inflation radius and cost values
- Designed to be extended with ML-based rule optimisation (planned)

## Dependencies

| Package | Purpose |
|---|---|
| `nav2_costmap_2d` | Costmap framework |
| `rclcpp`, `rclpy` | ROS 2 communication |
| `pluginlib` | Plugin loading |
| `cv_bridge` | OpenCV–ROS bridge |
| `nav2_dynamic_msgs` | Dynamic obstacle message types |

External packages required in your workspace:
- [`yolov8_ros`](https://github.com/LightProhvet/yolov8_ros)
- [`navigation2_dynamic`](https://github.com/LightProhvet/navigation2_dynamic) (includes `kf_hungarian_tracker` and `nav2_dynamic_msgs`)

## Installation

```bash
# Create workspace and clone all dependencies
mkdir -p ~/semantic_rules_ws/src && cd ~/semantic_rules_ws

# Install vcstool if needed
pip install vcstool

# Import all packages
vcs import src < semantic_rules.repos

# Install ROS dependencies
rosdep install --from-paths src --ignore-src -r -y

# Build
colcon build
source install/setup.bash
```

See [`semantic_rules_ws`](https://github.com/LightProhvet/semantic_rules_ws) for the ready-made workspace with the `.repos` file.

## Usage

```bash
# Launch full pipeline (detection → tracking → costmap)
ros2 launch semantic_rules tracker_converter_rules.launch.py
```

Configuration is done via `config/semantic_rules.yaml`. Each object class can be assigned a cost value and inflation radius.

## Configuration

```yaml
semantic_rules:
  ros__parameters:
    # Example: treat detected persons with high cost
    person:
      cost: 254
      radius: 1.0
    chair:
      cost: 128
      radius: 0.5
```

## Roadmap

- [ ] Simulation environment (Gazebo/Isaac)
- [ ] ML-based rule optimisation (automatic rule discovery)
- [ ] Unit tests and integration tests
- [ ] ROS Index release

## License

Apache 2.0 — see [LICENSE](LICENSE).
