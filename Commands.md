This is the commands page explaining the commands in carpet mod. Here all commands are listed and their functions are described.

# Commands

## General Carpet Settings Command (requires default OP privileges)

### Usage: /carpet

Displays the current version of carpet mod and lists the categories in chat

### Usage: /carpet list defaults

Lists the default configuration for this world stored in carpet.conf

### Usage: /carpet list

Lists all carpet rules

### Usage: /carpet list [tag]

Lists all carpet rules with the specified tag

### Usage: /carpet removeDefault [rule]

Removes the default configuration for the specified carpet on that world and restores back to the global default

### Usage: /carpet setDefault [rule]

Sets the default configuration for the specified carpet rule to the given value

### Usage: /carpet [rule] [value]

Sets the specified carpet rule to the specified value. This will be restored to the default configuration for this world stored in carpet.conf


## Camera Mode

### Usage: /c

Sets the player in [C]amera mode (Spectator with night vision and conduit power)

### Usage: /s

Sets the player back in [S]urvival mode (taking back night vision and conduit power)

## Distance

### Usage: /distance from [coordinate] to [coordinate]?

Returns the Spherical, Cylindrical and Manhattan distance between the specified coordinates. If `to` is not specified, uses current executor position

### Usage: /distance from [coordinate]?

Remembers starting coordinate for the player. If used without coordinates, current executor position is used.

### Usage: /distance to[coordinate]?

Prints distances to the target position assuming starting position remembered from `to` commmand. If used without coordinates, current executor position is used.

## Draw

### Usage: /draw sphere [center] [radius] [block]

Makes a sphere with the specified radius around the specified center coordinate out of the specified block

### Usage: /draw sphere [center] [radius] [block] replace [block/tag]

Makes a sphere with the specified radius around the specified center coordinate out of the specified block, but only the specified block/blocks that have the specified tag get replaced

## Info

### Usage: /info block [coordinate]

Gets the info for the block in the specified coordinate

### Usage: /info entity [selector]

Gets the info for the block in the specified selector

### Usage: /info block [coordinate] grep

Gets the specific info for the block in the specified coordinate defined in grep

### Usage: /info entity [selector] grep

Gets the specific info for the entity in the specified selector defined in grep

## Log

### Usage: /log

Lists the logging options in chat

### Usage: /log clear

Unsubscribes the player from all logs

### Usage /log counter [color]

Subscribes the player to the log of the specified counter color and shows it in their player list menu (TAB by default)

### Usage: /log counter clear

Unsubscibes the player from the counter log

### Usage: /log fallingBlocks [brief/full]

This wiki is incomplete. You can help by expanding it.

### Usage: /log fallingBlocks clear

Unsubscibes the player from the fallingBlocks log

### Usage: /log mobcaps [dimension/dynamic]

Subscribes the player to the mobcap log of the specified dimension or the dimension they are in if dynamic is selected. This shows the mobcaps in their player list menu (TAB by default)

### Usage: /log mobcaps clear

Unsubscibes the player from the mobcaps log

### Usage: /log packets

Subscribes the player to the packet log and shows incoming and outgoing packets in their player list menu (TAB by default)

### Usage: /log packets clear

Unsubscibes the player from the packets log

### Usage: /log pathfinding [2/5/10]

This wiki is incomplete. You can help by expanding it.

### Usage: /log pathfinding clear

Unsubscibes the player from the pathfinding log

### Usage: /log projectiles [brief/full]

This wiki is incomplete. You can help by expanding it.

### Usage: /log projectiles clear

Unsubscibes the player from the projectiles log

### Usage: /log tnt [brief/full]

When tnt goes boom, tells you where, when, how, why, who and what

### Usage: /log tnt clear

Unsubscibes the player from the tnt log

### Usage: /log tps

Subscriber the player to the tps log and shows tps (Ticks Per Second) and mspt (MilliSeconds Per Tick) in their player list menu (TAB by default)

## Perimeter Info

### Usage: /perimeterinfo coordinate

Returns the potential spawning spaces in 128-block radius around the specified coordinate

### Usage: /perimeterinfo coordinate [mob]

Returns the potential spawning spaces in 128-block radius around the specified coordinate and also the potential spawning spaces for the specified mob

## Ping

### Usage: /ping

Returns the latency of the player to the server