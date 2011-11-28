## Options in simpleserver.properties
These options are only loaded at startup.

* `allowFlight` Allows to use modified clients to fly
* `allowNether` Allows portals to take players to the Nether
* `alternateJarFile` Name of modified server jar file (e.g. CraftBukkit.jar)
* `c10tArgs` Script to run periodically (e.g. c10t world mapper)
* `c10tMins` Intervall for periodic script running
* `enableRcon` Use RCON
* `enableTelnet` Use telnet (experimental)
* `internalPort` Port to start the real Minecraft server on. Don't connect to that port!
* `ipAddress` IP address to accept connections on. You normally don't have to change this!
* `javaArguments` Add additional command line options when starting the server
* `levelName` Name of the world you want to play
* `memory` Maximal memory (RAM) to use (in MB)
* `overwriteArguments` Overwrite the default java arguments and only use the ones provided in javaArguments
* `port` The "real" port. Don't change this unless you have to.
* `pvp` Allow players to attack one-another.
* `rconPassword` Password for RCON
* `rconPort` Port for RCON
* `spawnAnimals` Spawn passive mobs
* `spawnMonsters` Spawn hostile mobs
* `telnetPassword` Password for telnet
* `telnetPort` Port for telnet
* `useSlashes` Use / instead of ! as command prefix
* `useXincgc` Use the Xincgc argument for better performance
* `viewDistance` Change how big area is sent/updated for the players
* `worldSeed` The seed that the world will use; if left empty, a random seed will be used

## Options in config.xml
* `announceBackup` Sends server wide in-game notifications when backing up
* `announceRestart` Sends server wide in-game before planned restarting
* `announceSave` Sends server wide in-game notifications when saving map
* `autoBackup` Automatically backup the world
* `autoBackupMins` Intervall for automated backup (in minutes)
* `autoRestart` Automatically restart the server
* `autoRestartMins` Intervall for automated restarting (in minutes)
* `autoSave` Automatically save the world
* `autoSaveMins` Intervall for automated saving (in minutes)
* `chatToConsole` display chat messages in the server console
* `custAuth` Allow the usage of CustAuth (see [[Custom Authentication]])
* `chatConsoleToOps` Send notifications to ops when executing console commands
* `debug` Turn on server debug
* `defaultGroup` Rank new users automatically get
* `exitOnFailure` Shut down server when experiencing major problems
* `forwardAllCommands` Forward absolutely every command to the mod
* `forwardChat` forward chat messages to the server
* `keepBackupHours` How long to keep backups (in hours)
* `localChatRadius` How far local chat can be heard
* `maxPlayers` Maximum number of players on the server
* `msgFormat` Format for chat messages. Only change if you know what you are doing!
* `msgTitleFormat` Format for chat messages with suer title.
* `msgWrap` Wrap chat messages to nicely fit the chat window
* `onlineMode` Only allow authenticated players to join
* `serverLanguage` Language code for localization. See [[Localization]].
* `showListOnConnect` Show a list of connected players when joining
* `useMsgFormats` Format chat messages
* `useWhitelist` Use the whitelist feature

## Hidden options
* `disableAddressFactory` Disable the LocalAddressFactory