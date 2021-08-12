Welcome to the Farm Expansion II wiki!

Farm Expansion II is a continuation of the original FarmExpansion mod from AdvizeGH.  I have continued his vision and matured the mod from a single hard coded expansion to a framework supporting modder definable content packs with farm maps that can be used as additional farming land.

The expansion farm supports:
* Barns
** all of the vanilla animals
* Coops
** all of the vanilla animals
* Shed
* Silo
* Jumino Huts

Expansion packs are author definable as to when the land can be sold and for how much.  Land be given to the Player after the requirements are met or the land can be put on sale when the requirements are met. 

Land can be available:
*  after X number of game days for price Y
* the Player reaches skill level X for skill Y
* the Player marries an NPC and family land is added to the Farmer's land
* complete Quest X and the land can be given or sold to the Player
* [[Prequisite Flags|All defined flags]]

File structure:

<pre>
Mod Folder 
      |----- manifest.json
      |----- expansion.json
      |----- assets
               |----- map.tbin
               |----- mini_map.png
               |----- world_map.png
</pre>

* [[manifest.json]] - standard SMAPI content pack manifest file.    
* [[Expansion Pack Configuration File|expansion.json]] - configuration file format.
* assets folder
** map.tbin - standard tbin file used for Stardew Valley mapping
** mini_map.png - a thumbnail image of the land that is displayed on the For Sale sign board in Town.
** world_map.png - the image to be merged into the Stardew world map

