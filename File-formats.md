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
`/width` (int) Width of the map.  
`/height` (int) Height of the map.  
`/map_id` (str) Unique ID of the map.  
`/aesthetic` (str) Which tileset to use. Currently unsupported.  
`/neighbour_north` (str) The map where player will move if he enters northern map border. Map with this ID must exist in the file.  
`/neighbour_south` (str) The same, southwards.  
`/neighbour_west` (str) The same, westwards.  
`/neighbour_east` (str) The same, eastwards.  
`/on_entrance` (str) The message displayed upon entering this map.  

## Map items
Available map symbols and their meanings:  
`.` Empty tile  
`~` Water tile  
`#` Impassable construction  
`S` Spawner  
`G` Gunner upgrade workshop  
`T` Thug upgrade workshop  
`^` Landmine (construction)  
`f` Headless fighter  
`r` Headless ranger  
`_` Hole  
`@` PC starting location. There should be exactly one such symbol on the map and it is ignored if PC enters the map from map border.  
`t` Thug  
`g` Gunner  
`R` Rocket (item)  
`L` Landmine (item)  
`B` Bottle (item)  
`F` Spawning flag (item)  