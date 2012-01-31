## Update to a newer version of SimpleServer
1. Make sure you first stop the server by typing `stop` into the console.
1. Simply download the [latest Simpler Server Wrapper](https://github.com/downloads/SimpleServer/SimpleServer/SimpleServer.zip) and unzip the files to the folder where you installed Simple Server by overwriting the old ones. Your world, config and option files are preserved and don't get affected by this.
1. Now just relaunch the server by running the _launch.bat_ on Windows, _launch.commnad_ on Mac OS X _launch.sh_ on Unix/BSD.

## Updating to a newer version of minecraft_server.jar
This is very easy. SimpleServer automatically recognizes if the _minecraft_server.jar_ file is missing and then downloads the latest release. 

1. First stop the server with the `stop` command.
1. Now just delete the old _minecraft_server.jar_.
1. Relaunch SimpleServer. 
1. It then downloads the latest release and starts it automatically.

If this for some reason doesn't work, you have to manually download the latest release from [minecraft.net](http://www.minecraft.net/download.jsp) and put it into your Simple Server folder.

## Update to a pre-release/weekly-snapshot of minecraft_server.jar

1. First stop the server with the `stop` command.
1. Download the minecraft_server.jar from: `assets.minecraft.net/<version>/minecraft_server.jar
    * <version> can be replaced with either `1_8-pre2` or YY`w`wwv.
      * Where: YY = year (Example: 11/12), ww = week (Example: 01/02/03/04), v = version (Example: a/b/c)
    * *Please note*: The pre-release/weekly-snapshot are subject to Mojang AB's control. So some files may once have been downloadable, but not now.
1. Replace the old minecraft_server.jar with the downloaded version.
1. Relaunch SimpleServer.