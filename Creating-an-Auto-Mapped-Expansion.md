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

# Expansion Info
In the expansion.json file you also specify some meta data about the mod:

<pre>
     "LocationName": "FarmExpansion",
     "DisplayName": "Classic Farm",
     "Description": "Classic map to that was part of the original version.",
     "Cost": 0,
     "Requirements": "",
     "LocationDefinition": "-1/-1/-1/-1/708 -1/708 -1/-1/-1/382 .05 770 .1 390 .25 330 1",
     "StockedPonds": true,
     "SeasonOverride":""
</pre>
* LocationName - a unique name that will be used internally to reference your expansion
* DisplayName - the name to be displayed by SDR aware mods
* Description - a description of the land that will be shown on the For Sale board
* Cost - how many gold pieces purchase the expansion
* Requirements - any requirements the player must meet before the expansion is available (see [[Condition Flags]] for details)
* LocationDefinition - this defines the Foraging, Artifact and fish details (see [Modding Wiki](https://stardewvalleywiki.com/Modding:Location_data) for details)
* StockedPonds - setting this to true will ensure that any ponds in your expansion will only have the fish you have defined.
* SeasonOverride - specify a permanent season for your expansion (spring, summer, fall, winter)

You can also specify an email to be sent to the player upon purchase of your expansion.
<pre>
  "MailId": "fe.classic.purchase",
  "MailContent": "Congratulations @,^^You have purchased the 'Classic Farm' parcel of land to the West of your current Farm.^^Signed^Dewey, Cheatem, and Howe^Attorney at law[#]Land Purchase",
</pre>



