# Beezig Commands
Below you will find a list of all the commands included with the plugin, along with a detailed description of their usage and purpose.

[param] is a **mandatory** parameter, while (param) is **optional**.

**!** Every `game` or `mode` parameter will ask for the shortcode of the game, not the full name, these are most notably:
`bed, bp, cai, dr, gnt, gntm, grav, hide, lab, mimv, sgn, sky & timv`.

**!** Every `map` parameter will ask for a specially formatted version to avoid confusions:
The map's name must replace spaces with underscores. (Special characters (colons etc.) must still be added!)
Example: `Hollywood_Hotel`.


## /addnote
> /addnote [message]

Adds a note to your Trouble in Mineville notepad.

**Exclusive to:** Trouble in Mineville

**Aliases:** `/addnote`, `/note`  
**See Also:** [/notes](#notes)
  
## /autovote
> /autovote [option] (mode_map)

Manages the autovoter.  

**Available `options`:**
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

**Aliases:** `/blockstats`, `/bs`

## /checkping
> /checkping [player]

Returns `player`'s latency in milliseconds.

**Aliases:** `/checkping`, `/cping`

## /cwr
> /cwr (player) (all)

Shows your (or `player`'s, if specified) best and worst DeathRun times according to the difference between them and the respective World Records.

The `all` option will show the time difference for each map you have a PB on, rather than just the best/worst ones.

**Aliases:** `/cwr`, `/bestmap`

## /customtest
> /customtest [option] (message)

Manages the custom test messages for Trouble in Mineville.

**Available `options`:**
* `add`: _Adds_ `message` _to the list of custom test messages._
* `remove`: _Removes_ `message` _from the list of custom test messages._
* `list`: _Lists your custom test messages._ (`message` is not required.)

**Aliases:** `/customtest`, `/ctest`

## /drbest
> /drbest [player] [map]

Shows the DeathRun kills and deaths records for `player` on the specified `map`.

**Aliases:** `/drbest`, `/drrec`

## /leaderboard
> /leaderboard [start] [end] (game)

Fetches leaderboard data from the API and shows a nicely colored leaderboard.
If no `game` is specified, the currently played game will be used.

Both `start` and `end` are inclusive, so running `/leaderboard 1 10 bed` will return leaderboard data for #1-#10 (included).

**Aliases:** `/leaderboard`, `/lb`, `/leaderboards`

## /math
> /math [expression]

With the `/math` command you can execute arithmetical expressions in your Minecraft instance.
More: [Math Expressions](https://github.com/RoccoDev/5zig-TIMV-Plugin/wiki/Math-expressions)

Basic operations are supported, but also roots, powers and more - a small quick calculator.

All the supported Math operations can be found [here](https://www.w3schools.com/js/js_math.asp).

**Aliases:** `/math`

## /medals
> /medals (player)

Simply shows how many medals you or any other `player` has.
An empty `player` will return your medals.

**Aliases:** `/medals`

## /msg
> /msg (player)

Allows you toggle private messages to `player` just like you can do with `/p` for parties.
Doing just `/msg` will stop automatically sending messages.

**Aliases:** `/msg`, `/tell`

## /monthly
> /monthly [rank] (game)

Shows you which player is on `rank` fitted with his points and other calculated stats.
If no `game` is specified, the current game will be used.

**Exclusive to:** Trouble in Mineville, Deathrun & BedWars, but can be executed anywhere.

**Aliases:** `/monthly`

## /notes
> /notes

Lists all notes you added in your current TIMV game via `/addnote`.

**Exclusive to:** Trouble in Mineville

**Aliases:** `/notes`  
**See Also:** [/addnote](#addnote)

## /pb
> /pb [player] (map)

Displays the personal best (fastest time) of the `player` on the named `map`.
If no `map` is specified, the current map will be used.

**Exclusive to:** DeathRun

**Aliases:** `/pb`

## /playerstats
> /ps (game)

Ranks all the players in your lobby/hub by the points in the game you specified.
This makes it easy to indentify the top players in your game. (It may take a few seconds!)
If no `game` is specified, the current game will be used.

**Aliases:** `/ps`, `/playerstats`

## /ranks
> /ranks (game)

This will display all ranks and required points for `game`. (Stored internally!)
If no `game` is specified, the current game will be used.

**Aliases:** `/ranks`

## /revote
> /revote

This command will retrigger the autovote process, used, for example, after editing favourite maps.

**Aliases:** `/revote`, `/rev`

## /report
> /report [player(s)] [reason(s)]

This command allows you to report other players to the moderators, as a test. It will alert all moderators on the Hive Unofficial Discord by @tntdragonmc as well as notifying all moderators using Beezig in chat.

Please do not report chat offenses. Additionally, there is no need to report the same person twice.

**Example:** `/report RoccoDev, ItsNiklass AntiKnockback, Kill Aura`

**Aliases:** `/report`

## /rig
> /rig

Joke command for lucky crates.

**Aliases:** `/rig`

## /servercommand
> /servercommand [command]

Beezig's commands automatically have priority over Hive's commands. If for whatever reason we are accidentally overwriting a Hive command, you can use this to except your `command` from our system.

**Aliases:** `/servercommand`

## /setdisplayname
> /sdn [newname] [target]

Test command with limited usability. Changes `target`'s 'tab'-name to `newname`, color codes (&) supported.  

**Aliases:** `/setdisplayname`, `/sdn`

## /settings
> /settings [option]

**Manages Beezig's settings.**

**Available `options`:**
* `list`: Lists all available settings with their value and descripiton. (A lot!)
* `filter [gamemode]`: Does the same as `list` but only settings regarding `gamemode` are returned.
    * `gamemode = global` for general settings.

* `[setting] (true/false)`: Changes the value of `setting` to either true or false.
    * Make sure to fully type out the setting. (Case-Insensitive!)

**Example:** `/settings autovote_random false`

**Aliases:** `/settings`

## /shrug
> /shrug (message)

¯\\\_(ツ)_/¯
Fun command. Either sends the shrug emote or appends it to `message`.

**Aliases:** `/shrug`

## /tokens
> /tokens (player)

Simply shows how many tokens you or any other `player` has.
An empty `player` will return your tokens.

**Aliases:** `/tokens`

## /uuid
> /uuid [player] (c)

Shows the UUID of `player`. If `c` is present, the UUID will be copied to your clipboard.

**Aliases:** `/uuid`

## /volume
> /volume [0-100]

Allows you to toggle the volume of the internal BP jukebox between 0% and 100%. (35% is recommended)

**Exclusive to:** BlockParty

**Aliases:** `/volume`, `/vol`

## /winstreak
> /winstreak (mode)

Gives you information about your current/best winstreak in `mode`.
If `mode` is not specified, the current mode will be used.

**Aliases:** `/winstreak`, `/streak`

## /wr
> /wr (map)

Displays the world record (fastest time on [speedrun.com](https://www.speedrun.com/mcm_hivemc)) on the named `map`.
If no `map` is specified, the current map will be used.

**Exclusive to:** DeathRun

**Aliases:** `/wr`

## /zig
> /zig [player/-a]

Checks if `player` has once in their lifetime launched 5zig. Not if he is currently using 5zig!

If you instead of a player, specify `-a` **all** players in the current lobby will be checked (Similar to /ps).
 
**Aliases:** `/5zig`, `/zig`
