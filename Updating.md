## Update to a new version of SimpleServer
1. Make sure you first stop the server by typing `stop` into the console.
1. Simply download the [latest Simpler Server Wrapper](https://github.com/downloads/SimpleServer/SimpleServer/SimpleServer.zip) and unzip the files to the folder where you installed Simple Server by overwriting the old ones. Your world, config and option files are preserved and don't get affected by this.
1. Now just relaunch the server by running the _launch.bat_ on Windows or _launch.sh_ on Unix platforms.

## Update to a new version of minecraft_server.jar
This is very easy. SimpleServer automatically recognizes if the _minecraft_server.jar_ file is missing and then downloads the latest release. 

1. First stop the server with the `stop` command.
1. Now just delete the old _minecraft_server.jar_ and relaunch Simple Server. 
1. It then downloads the latest release and starts it automatically.

If this for some reason doesn't work, you have to manually download the latest release from [minecraft.net](http://www.minecraft.net/download.jsp) and put it into your Simple Server folder.