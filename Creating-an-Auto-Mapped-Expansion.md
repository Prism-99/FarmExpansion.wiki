An auto-mapped expansion does not specify details of where it is to be mapped, it just provides details on how it is to be mapped in.

# Map
The map itself can be any TMX map using the standard Stardew Valley layout.  The map is required to have an exit of each of the 4 sides of the map.  The exit should be 2 or 3 tiles wide.  The exits can be anywhere on the edge of map.

For each exit the following parameters are required:
* location of the warp in points
* location of the warp out points
* location where SDR will place a path block when the exit is not in use

Sample entry for an exit:
<pre>
{
     "PatchSide": 0,
     "WarpIn": {
        "NumberofPoints": 2,
        "X": 38,
        "Y": 0
      },
      "WarpOut": {
        "NumberofPoints": 2,
        "X": 38,
        "Y": -1
      },
      "WarpOrientation": 1,
      "PathBlockX": 38,
      "PathBlockY": 5
    }
</pre>

## Options
### Sign Post
The coordinates for a sign post can be supplied and a sign post indicating the name of the next expansion will be inserted into your map

<pre>
"Sign": {
     "UseSign": true,
     "UseFront": true,
     "Position": {
          "X": 40,
          "Y": 60
     }
}
</pre>

### Warp Cave Entrance
The coordinates of a cave entrance on your map can be provided to allow the player to use the Farm Expansion Warp Network to get to your expansion.

<pre>
 "CaveEntrance": {
    "WarpIn": {
      "X": 42,
      "Y": 6
    },
    "WarpOut": {
      "X": 42,
      "Y": 5
    }
  }
</pre>

# Artwork
Two PNG files are required for the content pack:
* a thumbnail to be shown on the for sale board (300x200)
* a thumbnail to be used for the wold map (any size, it will be scaled)

The names of these files are specified in the expansion.json file.



