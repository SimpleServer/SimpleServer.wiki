SimpleServer is perfectly suited and compatible to work in sync with Bukkit Servers.

## Installation
* Copy the Bukkit jar file into the same directory as SimpleServer.jar
* Edit the simpleserver.properties file:
    * Change the line/option `alternativeJarFile=` to `alternativeJarFile=craftbukkit-0.0.1-SNAPSHOT.jar`  (or what your Bukkit jar file is named)
* Edit [[config.xml]]:
    * Add `forwardUnknownCommands="true"` to the groups that you want that can use CraftBukkit commands.

## Configuration
You can use the permissions of SimpleServer to control the execution of Bukkit commands. Simply add the command to the [[config.xml]] file like this:
```
<command name="{command}" allow="{group no.}" />
```
For an explanation on the syntax see the [[config.xml]] for guidance.

## FAQ
### This `/command` has stopped working.
You probably installed a plugin which overrides the default `/command` console commands. To fix this you will need to remove the plugin.