# Topological Navigation 2 Testing

UNDER CONSTRUCTION

As members of the topological navigation 2 development team implement new features, please add instructions for testing them to this wiki - edit it as you see fit.

Upstream: [https://github.com/LCAS/topological_navigation/tree/toponav2-devel](https://github.com/LCAS/topological_navigation/tree/toponav2-devel)

Latest Changes: [https://github.com/adambinch/topological_navigation/tree/edge_reconf](https://github.com/adambinch/topological_navigation/tree/edge_reconf)

## Map Manager 2

To convert an old format map `tmap.tmap` to a new format map `tmap.yaml` first load the old map using the map manager:
```
rosrun topological_navigation map_manager.py -f /path/to/old/map/tmap.tmap
```
The `-f` arg tells the map manager to load the tmap directly from its file, rather than mongodb. The conversion will happen automatically. Call the following service to write the new format map to a file: 
```
rosservice call /topological_map_manager2/write_topological_map "filename: ''"
```
If you dont provide a filename the map manager 2 will save the new format map to the same location as the old format map, and with the same name (except with a  `yaml` extension rather than a `tmap` extension).

To load a new format map `tmap.yaml` use the map manager 2:
```
rosrun topological_navigation map_manager2.py /path/to/new/map/tmap.yaml
```
The map manager 2 converts new format maps (broadcast on the topic `/topological_map_2`) to the old format (broadcast on the topic `/topological_map`). This allows nodes/actions that rely on the old map format to function whilst using/testing features from the new map.


## TMULE

A tmule script `/RASberry/rasberry_bringup/tmule/toponav2-devel.yaml` has been made which launches the components needed to run the navigation only, including the `move_base`, `row_traversal` and `row_change` actions, and topological navigation 2. 

This tmule script uses launch files to run topological navigation 2, specifically  `/RASberry/rasberry_navigation/launch/topological_map_manager2_central.launch` and `/RASberry/rasberry_navigation/launch/topological_navigation2_robot.launch`.

Example launch command:
```
tmule -c $(rospack find rasberry_bringup)/tmule/toponav2-devel.yaml -W 3 launch
```


## Edge Reconfigure

```yaml
config:
- name: forward_speed
  namespace: row_traversal
  value: 1.2
```


