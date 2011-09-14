SimpleServer is perfectly suited to work with Bukkit.

## Installation
* Copy the CraftBukkit.jar into the same directory as SimpleServer.jar
* Edit the simpleserver.properties file 
    * Change the line `alternativeJarFile=` to `alternativeJarFile=craftbukkit-0.0.1-SNAPSHOT.jar`  (or how else your bukkit .jar is named)
* Edit [[config.xml]]
    * Add `<forwardUnknownCommands />` to all groups you want to use CraftBukkit commands.

## Configuration
You can use the permissions of SimpleServer to control the execution of Bukkit commands. Simply add the command to the [[Permissions.xml]] file like this:
```
<command name="worldedit" allow="3+" />
```
For an explanation on the syntax see the [[Permissions.xml]] guide.

## FAQ
### `/time` or `/give` stopped working
You probably installed a plugin which overrides the default `time` or `give` console commands. To fix this you need to remove the plugin.