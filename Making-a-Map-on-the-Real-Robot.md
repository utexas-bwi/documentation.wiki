### Start mapping

We don't have a top-level launch file for mapping. Run the following commands:

-   Start the ROS Master:

`roscore`

-   Start the Hokuyo configuration along with the rest of the robot:

`roslaunch segbot_bringup segbot_v2.launch`

-   Makes a GUI for seeing the map as its made:

`roslaunch segbot_navigation rviz.launch`

-   Finally, run gmapping. Gmapping will take laser data and produce a map:

`roslaunch segbot_navigation gmapping.launch`

### Robot tele-operation and saving maps

While you are mapping, you will have to teleoperate the robot manually. Plug an external USB keyboard into the computer and use the teleoperation script to get control of the robot:

`rosrun segbot_bringup teleop_twist_keyboard`

It's generally not possible for gmapping to do loop closures over large areas. Try to complete the map in small areas with small loops. Continuously save the map using the `map_saver` script:

`rosrun map_server map_saver -f mapname`

This will produce 2 files: mapname.pgm and mapname.yaml. Save subsequent maps with different filenames, as you might have to manually stitch maps later by hand.
