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
* `place`: _Places the given map to a different place._
    * The correct syntax is `/autovote place mode_map place`.
    * Ex. `/autovote place bed_food 1` will move Food to 1st place.

`mode_map` is the gamemode's shortcode, an underscore, and the map's name with spaces replaced with underscores.
  _Special characters (colons etc.) must still be added!_

**Example:** `/autovote add timv_mineville:_classic`

**Aliases:** `/autovote`, `/avote`

## /beezig
> /beezig (commands)

Basic command that shows information about your current Beezig version.  
The `commands` option will return a list of all the registered commands.

**Aliases:** `/beezig`

## /bparty
> /bparty [option] [param1] (param2)

Asks the current online Beezig users to join your party.

**Available options:**
* `search`: _Requests a party._
    * `param1` is the amount of players needed, ex. `1`
    * `param2` is the reason of the party, ex. `BedWars Duos`

* `accept`: _Accepts a pending Beezig party invite._ 
    * `param1` is the **exact** name of the requester, ex. `RoccoDev`
    * `param2` is not required.

**Aliases:** `/bparty`

## /blockstats
> /blockstats list [player]

Returns a list of `player`'s Hide And Seek blockstats.

**Exclusive to:** Hide And Seek, but can be executed anywhere.  
**Aliases:** `/blockstats`, `/bs`

## /checkping
> /checkping [player]

Returns `player`'s latency in milliseconds.

**Aliases:** `/checkping`, `/cp`

## /cwr
> /cwr (player) (all)

Shows your (or `player`'s, if specified) best and worst DeathRun times according to the difference between them and the respective World Records.

The `all` option will show the time difference for each map you have a PB on, rather than just the best/worst ones.

**Exclusive to:** DeathRun, but can be executed anywhere.  
**Aliases:** `/cwr`, `/bestmap`

## /customtest
> /customtest [option] (message)

Manages the custom test messages for Trouble in Mineville.

**Available options:**
* `add`: _Adds_ `message` _to the list of custom test messages._
* `remove`: _Removes_ `message` _from the list of custom test messages._
* `list`: _Lists your custom test messages._ (`message` is not required.)

**Exclusive to:** Trouble in Mineville, but can be executed anywhere.  
**Aliases:** `/customtest`, `/ctest`

## /drbest
> /drbest [player] [map]

Shows the kills and deaths records for `player` on the specified `map`.

**Exclusive to:** DeathRun, but can be executed anywhere.  
**Aliases:** `/drbest`, `/drrec`

## /leaderboard
> /leaderboard [start] [end] [mode]

Fetches leaderboard data from the API.

Both `start` and `end` are inclusive, so running `/leaderboard 1 10 bed` will return leaderboard data for #1-#10 (included).

**Aliases:** `/leaderboard`, `/lb`, `/leaderboards`