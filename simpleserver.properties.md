This article describes the simpleserver.properties file used instead to configure SimpleServer and to overwrite the usual minecraft_server.jar configuration. It can be found inside the same folder of your server directory.

* `allowFlight` If set to `true`, then modified clients can be used to "fly/hover".
* `allowNether` If set to `true`, then portals (ID:90) can take players to the Nether.
* `alternateJarFile` Name of modified minecraft server jar file (e.g. CraftBukkit.jar)
* `c10tArgs` Scripts to run periodically (e.g. c10t world mapper)
* `c10tMins` Interval for periodic script to run
* `enableCustAuthExport` Export Custom Authentication
* `enableRcon` If set to `true`, your server can be accessed using RCon
* `enableTelnet` If set to `true`, your server can be accessed using `telnet {IP} {telnet port}`
* `gameMode` Set the Default GameMode of Players (0 = Survival; 1 = Creative)
* `internalPort` Port to start the minecraft server jar on. Don't connect to that port!
* `ipAddress` IP address to accept connections on. You normally don't have to change this!
* `javaArguments` Add additional command line options when starting the server
* `levelName` Name of the world you want to play/save
* `memory` Maximal amount of memory (RAM) to use (in MB)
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
* `useXincgc` Use the `-Xincgc` argument for better performance
* `viewDistance` Change how big area is sent/updated for the players
* `worldSeed` The seed that the world will use; if left empty, a random seed will be used
