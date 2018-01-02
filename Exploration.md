WARNING: The contents of this page are largely unimplemented. While the basic mechanics are more or less finished, many of the mechanics described here will not be functional.

# The Map

The game map is contained within a 2d list of Tile objects. Although the map need not be the same width and height, each column must be the same height as the others, and each row must be the same length. (TODO) The player is able to move from one map to another using Embark tiles. Maps may be randomly generated, or preset (as with towns and things).

(TODO) Certain maps may be marked as Checkpoints. While in a checkpoint, the player is able to sleep to regain health, and can fast-travel back to town if they wish. Fast-travel is only possible between towns, and costs money; if the player wishes to reach any other checkpoint, they must travel there by foot.

# Movement

The player can move through the map orthogonally. Importantly, the up, down, left, and right buttons do not translate directly to north, south, east and west on the map. Instead, the left and right buttons move the player left and right across the screen, while the up and down buttons move the player towards local north and local south, as well as rotating the map clockwise/counterclockwise. (This is currently slightly unintuitive, and I may need to look into changing it in the future.)

The game map is represented visually using the BigTileHandler. In the Start method, BigTileHandler creates a 2d list containing BigTile objects, which contain a set of IntVector2 coords that represent a tile in the game map, as well as a reference to a gameObject. Each time the player rotates the map using the up or down button, BigTileHandler activates each BigTile that corresponds to the tile in the row/column that the player occupies, and sets their position according to their position in the map. The process by which this occurs is very complicated and scary.

# Tiles

Each tile has a type, a sprite, a triggered bool, a list of set pieces and a function. The function is run whenever the player passes over the center of the BigTile that represents it.

TileTypes can be any of the following values:

TileType.Start - The tile the player starts on. Each map should contain exactly one of these.
TileType.End - The tile the player exits the map from. Used in procedurally generated maps. 
TileType.None - Tiles which the player cannot travel on. Used to fill spaces in-between other tiles.
TileType.Other - Every other tile uses this type.

The triggered variable is used by the tile to determine whether or not the player has visited it yet. It has no inherent value, and must be used by the tile's function.