# Quick Topological Navigation in simulation tutorial (ROS 2)

Run the complete topological navigation stack with a simulated robot, send it to a node, and then create your own map. No robot and no Nav2 installation are needed: `topological_nav_simulator` provides fake Nav2 action servers.

> The previous ROS 1 version of this tutorial (Thorvald simulator, `rosrun`, MongoDB) is in the git history of this wiki.

## Build and run

### 1. Build

Requires ROS 2 Humble or Jazzy.

```bash
mkdir -p ~/ws/src && cd ~/ws/src
git clone https://github.com/LCAS/topological_navigation.git
cd ~/ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

### 2. Launch the stack

```bash
ros2 launch topological_navigation topological_navigation.launch.py
```

This loads the default Riseholme map (`riseholme.tmap3.yaml`) and starts, in order: map manager, localisation, the fake Nav2 server, the navigation server, the map visualiser, RViz and the web app. Use `rviz:=false`, `web_app:=false` or `fake_nav2:=false` to leave components out, and `map_path:=/path/to/map.tmap2.yaml` to use another map (set `initial_x` and `initial_y` to a position on that map). See the [README](https://github.com/LCAS/topological_navigation/blob/main/README.md#launching-the-system) for all arguments.

### 3. Send the robot to a node

- **Web app**: open <http://localhost:8083/> and click a node.
- **RViz**: right-click a node marker and choose **Navigate Here** (the visualiser has to run with a map).
- **Command line**:

```bash
ros2 action send_goal /topological_navigation \
    topological_navigation_msgs/action/GotoNode "{target: 'node_name'}"
```

Useful topics while it runs:

```bash
ros2 topic echo /current_node
ros2 topic echo /closest_node
ros2 topic echo /topological_navigation/Route
```

In RViz the `topological_map_visualisation` and `topological_route_visualisation` marker arrays show the map and the planned route.

### 4. Create your own map

The recorder adds a node every `node_distance` metres while the robot moves. In the simulator the robot moves when it receives Nav2 goals.

```bash
# Terminal 1: simulator (no map needed)
ros2 launch topological_nav_simulator fake_nav2.launch.py

# Terminal 2: recorder
ros2 run topological_navigation map_recorder.py

# Terminal 3: start recording (Ctrl-C or cancel the goal to stop)
ros2 action send_goal /record topological_navigation_msgs/action/RecordMap \
    "{map_name: 'my_map', node_distance: 1.0}"

# Terminal 4: drive the simulated robot around
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
    "{pose: {header: {frame_id: 'map'}, pose: {position: {x: 5.0, y: 3.0}, orientation: {w: 1.0}}}}"

# After stopping the recording, save the map
ros2 service call /map_recorder/save_map topological_navigation_msgs/srv/WriteTopologicalMap \
    "{filename: '/tmp/my_map.tmap2.yaml'}"
```

The recorder reads the pose from `nav_msgs/Odometry` on `/odometry/global` (parameter `pose_topic`), which the simulator publishes. If the robot re-enters the influence zone of an existing node, that node is reused and linked (loop closure), and nodes are connected with bidirectional edges. Other recorder services: `add_node`, `delete_last_node`, `reset_map`, `load_map`.

Then check and run it:

```bash
ros2 run topological_navigation validate_map.py /tmp/my_map.tmap2.yaml
ros2 run topological_navigation map_analyser.py analyse /tmp/my_map.tmap2.yaml --svg /tmp/my_map.svg
ros2 launch topological_navigation topological_navigation.launch.py map_path:=/tmp/my_map.tmap2.yaml \
    initial_x:=0.0 initial_y:=0.0
```

A recorded map inherits `actions` and `definitions` from the map published on `/topological_map_2`, or uses defaults. To adjust nodes afterwards, edit the YAML by hand ([Topological YAML Format](Topological-YAML-Format)) or drag nodes in RViz with `topological_map_visualiser.py` (`edit_mode:=true`) and save with the `/topological_map_visualiser/save_map` service.

On a real robot you can instead record with a joystick using `ros2 run topological_navigation manual_topomapping.py` (see the README for its parameters).

## Troubleshooting

| Symptom | Check |
|---------|-------|
| Navigation server never becomes ready | It waits for `/topological_map_2` and for `/closest_node`; check that the map manager and localisation are running and that TF `topo_frame_id -> base_link` exists |
| `current_node` is always `none` | The robot is outside every influence zone; set `initial_x`/`initial_y` to a node position |
| Goal rejected or nothing moves | The action server named in the map's `actions` (for example `/navigate_to_pose`) must be running |
