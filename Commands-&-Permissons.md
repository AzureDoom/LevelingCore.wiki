## `/showstats`
Opens the player stats GUI, allowing players to view their current leveling stats. This command is only available if the leveling system is initialized and stat points are enabled in the configuration.

### Permission
`levelingcore.showstats`

## `/setlevel`
Sets a player’s level to an exact value. This directly overwrites the player’s current level.

### Required Arguments
`<player>` — Target player

`<level>` — Level to set the player to

### Permission
`levelingcore.setlevel`

## `/addlevel`
Adds a specified number of levels to a player.

### Required Arguments
`<player>` — Target player

`<level>` — Number of levels to add

### Permission
`levelingcore.addlevel`

## `/removelevel`
Removes a specified number of levels from a player.

### Required Arguments
`<player>` — Target player

`<level>` — Number of levels to remove

### Permission
`levelingcore.removelevel`

## `/addxp`
Adds experience points (XP) to a player and recalculates their level accordingly.

### Required Arguments
`<player>` — Target player

`<xpvalue>` — Amount of XP to add

### Permission
`levelingcore.addxp`

## `/removexp`
Removes experience points (XP) from a player and updates their level if necessary.

### Required Arguments
`<player>` — Target player

`<xpvalue>` — Amount of XP to remove

### Permission
`levelingcore.removexp`