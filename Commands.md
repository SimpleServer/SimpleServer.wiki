## Ingame Help
* Type `/help` to get a list of all available commands
* Type `/help <command>` to get help for a specific command

## Command Reference
* `/area` -- Show the name of current area
* `/backup [TAG|list] [LISTSIZE]` -- Backup the map
* `/ban PLAYER [REASON]` -- Kick and ban the named player
* `/banip IPADDRESS` -- Kick and ban players with this IP
* `/chat MODE [ARGUMENTS]` -- Set default chatroom
* `/dimension [DIMENSION] MESSAGE` -- Send message only in specified dimension and to yourself
* `/enchant [ITEM | add ID:LEVEL | give | remove ID]` -- Spawns enchanted items
* `/external` -- External command
* `/give` -- Spawn items for players
* `/give ITEM[:DAMAGE] [AMOUNT]` -- Spawn items for yourself
* `/giveplayer PLAYER ITEM [AMOUNT]` -- Spawn items for another player
* `/gps [PLAYER]` -- Display block coordinates of named player or yourself
* `/help [COMMAND]` -- List commands or get help for one command
* `/home [COMMAND] [NAME]` -- Modify and teleport to homes
* `/idbehold` -- Make tools work instantly for yourself
* `/iddqd` -- Make yourself invulnerable to other players attacks
* `/kick PLAYER [REASON]` -- Kick the named player from the server
* `/kit [KIT]` -- Display all kits or give yourself the named kit
* `/listips` -- Display the name and IP of each connected player
* `/local MESSAGE` -- Send a chat message to nearby players
* `/localtoggle [on|off]` -- Toggle local chat mode
* `/lock [name|list]` -- Create or list locked chests
* `/login PLAYER PASSWORD` -- Login using CustAuth.
* `/me MESSAGE` -- sends a message like _* Notch's a nice guy_
* `/motd` -- Display the message of the day
* `/mute PLAYER` -- Block the named player from normal chat
* `/myarea [start|end|save|unsave|rename]` -- Manage your personal area
* `/mystats` -- Display your statistics
* `/ok PLAYER` -- Agree a visit request
* `/rcon COMMAND ARGUMENTS...` -- Execute a command on the server console
* `/register [OLD PASSWORD] NEW_PASSWORD NEW_PASSWORD` -- Set or change password for CustAuth.
* `/reload` -- Reread the configuration files from disk
* `/rename PLAYER RENAME` -- Constantly rename a player.
* `/reply MESSAGE` -- Sends a message to the player that last told you something
* `/restart` -- Stop the Minecraft server and start it again
* `/rollback [force] [TAG|@NUMBER]` -- Reset the servers status to a previous backup
* `/rules` -- Display the server rules
* `/save` -- Store configuration to disk and force a map save
* `/servertime` -- Display the real-world time of the server
* `/setgroup PLAYER GROUP` -- Set the group ID of the named player
* `/setipgroup IP|Player` -- Set the group ID of an IP address
* `/spawn` -- Teleport to spawn
* `/stop` -- Shutdown the entire server
* `/teleport PLAYER1 PLAYER2` -- Teleport the first player to the second
* `/tell PLAYER MESSAGE...` -- Send a message to the named player
* `/time [set] [number|day|night|unfreeze] [freeze]` -- Set or freeze time
* `/unban PLAYER` -- Remove the named player from the ban list
* `/unbanip IPADDRESS` -- Remove the IP address from the ban list
* `/unlock [name]` -- Unlocks locked chests
* `/unmute PLAYER` -- Allow the named player to use normal chat again
* `/unwhitelist PLAYER` -- Remove player from server access list
* `/visit PLAYER` -- Teleport to the player if he agrees with ok
* `/warp [list|remove|add] [name]` -- Use and manage waypoints
* `/warpmeto PLAYER` -- Teleport to the named player
* `/warptome PLAYER` -- Teleport the named player to you
* `/whitelist PLAYER` -- Add player to server access list
* `/who` -- Display online players names
* `/xp [PLAYER] AMOUNT` -- Gives XP to a player

## Aliases
Commands can have aliases that you can set in the _permissions.xml_ file. Some commands like `tell` with `t` and `local` with `l` already got aliases. Feel free to add your own over the `aliases="alias1,alias2"` attribute for every command in _permissions.xml_. but be sure to only use every command name once.
