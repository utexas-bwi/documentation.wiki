We provide a logical navigator node that can navigate to a door, etc. and report its region and navigate to an object. To use this logical navigator node, first obtain a semantic map. If you do not have a semantic map, generate one by following the tutorial: [Generating a Semantic Map](./Generating-a-Semantic-Map).

A semantic map consists of 4 parts:

1.  A ROS map (yaml + pgm file)
2.  A yaml file identifying locations
3.  A yaml file identifying doors
4.  A yaml file identifying objects (optional)

To use the logical navigator, write a launch file as follows:

<launch>
`  `<arg name="dir_path" default="$(find bwi_coffee)/config/simulation" />`         `
`  `<arg name="map_file" default="$(find utexas_gdc)/maps/3ne.yaml" />`             `
`  `<arg name="location_file" default="$(arg dir_path)/locations.yaml" />`          `
`  `<arg name="door_file" default="$(arg dir_path)/doors.yaml" />`                  `
`  `<arg name="object_file" default="$(arg dir_path)/objects.yaml" />` `
`                                                 `
`  `<node name="segbot_logical_navigator" pkg="segbot_logical_translator"
         type="segbot_logical_navigator">`                                         `
`    `<param name="map_file" value="$(arg map_file)" />`                            `
`    `<param name="door_file" value="$(arg door_file)" />`                          `
`    `<param name="location_file" value="$(arg location_file)" />`                  `
`    `<param name="object_file" value="$(arg object_file)" />`                      `
`  `</node>
</launch>

And you're done!
