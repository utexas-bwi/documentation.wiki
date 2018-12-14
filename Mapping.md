## Creating a New Map

Instead of launching the robot with bwi_launch, run this launch file:

V2: 

``` 
roslaunch segbot_navigation robot_with_gmapping_v2.launch
```
V3: 
```
roslaunch segbot_navigation robot_with_gmapping_v3.launch
```

This will bring up the necessary tools to create the map and visualize it as it's being computed.

In order to driver the robot around you must also run the keyboard teleoperation node, 
```
rosrun segbot_bringup teleop_twist_keyboard
```

## Saving the Map

Once you have generated the map, do

```
rosrun map_server map_saver -f path/name
```

> Make sure you're still running gmapping, since gmapping does not save the map it generates

This will produce two files: name.pgm and name.yaml

## Annotating the Map

To annotate the map, do

```
rosrun bwi_planning_common logical_marker_map _file:=map_file.yaml _data_directory:=map_dir
```

Map annotations are typically kept in an isolated directory with the map yaml file as well.