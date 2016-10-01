#  Level file format
##  General file structure
The level file consists of two parts: tags and the map itself. Tags describe map-related variables and should have a form of   `/<tag_name> <tag_value>`   The list of currently supported tags and their types is provided below. The map, which should follow all the tags, is a typical roguelike map built from a limited list of characters. All the available characters are listed below, as well. File should end with an empty line.
There may be more than one map in the file; if so, they should be separated by empty lines.

## Example of a correct file

***
`/height 15`  
`/width 20`  
`/map_id rooms`  
`####################`  
`#..................#`  
`#..................#`  
`#..S...............#`  
`#..................#`  
`#..................#`  
`#..................#`  
`###############....#`  
`#..................#`  
`#..................#`  
`#..................#`  
`#..@...............#`  
`#..................#`  
`#..................#`  
`####################`  


***

## Tag list
`/width` (int) Width of the map  
`/height` (int) Height of the map  
`/map_id` (str) Unique ID of the map  

## Map items
Available map symbols and their meanings:  
`.` Empty tile  
`#` Impassable construction  
`S` Spawner  
`^` Landmine (construction)  
`f` Headless fighter  
`_` Hole  
`@` PC starting location. There should be exactly one such symbol on the map  
`z` basic thug  
`R` rocket (item)  
`L` landmine (item)  
`B` bottle (item)  
`F` spawning flag (item)  