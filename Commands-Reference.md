# Beezig Commands
Below you will find a list of all the commands included with the plugin, along with a detailed description of their usage and purpose.

[param] is a **mandatory** parameter, while (param) is **optional**.

## /addnote
> /addnote [message]

Adds a note to your Trouble in Mineville notepad.
  

**Exclusive to:** Trouble in Mineville  
**Aliases:** `/addnote`, `/note`
  
## /autovote
> /autovote [option] (mode_map)

Manages the autovoter.  

**Available options:**
* `add`: _Adds a map to your favorites._ (Note: `mode_map` is _mandatory_)
* `remove`: _Removes a map from your favorites._ (Note: `mode_map` is _mandatory_)
* `list`: _Lists your favorite maps for the given mode._ (Note: the correct syntax is `/autovote list mode`)

`mode_map` is the gamemode's shortcode, an underscore, and the map's name with spaces replaced with underscores.
  _Special characters (colons etc.) must still be added!_

**Example:** `/autovote add timv_mineville:_classic`

**Aliases:** `/autovote`, `/avote`
