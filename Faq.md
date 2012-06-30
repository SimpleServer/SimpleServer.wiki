This page sums up a large amount of questions, along with accurate answers. If you cannot find your problem on this page, try searching the forum topic [here](http://www.minecraftforum.net/viewtopic.php?f=1023&t=336496) or join us in our irc channel at *irc.euirc.net#SimpleServer*. ([direct link to mibbit](http://www.mibbit.com/?server=irc.euirc.net&channel=%23SimpleServer))

## General

### What is SimpleServer?
SimpleServer is a wrapper application that tunnels traffic to a local minecraft server. It provides extra functionality, grief protection, and admin functionality. SimpleServer launches and modifies traffic going to and from the minecraft server. It does not modify the server itself, and so it cannot provide a plugin/API/addon interface (such as within bukkit or hMod).

### Why SimpleServer?
SimpleServer is, as its name implies, simple to use. Easy to setup and maintain with a low barrier to entry. You don't have to take an afternoon off to learn how to use this system. SimpleServer is a one stop shop for chat functions, area protection, commands, and group functions. Its functionality grows with each version. Even better, SimpleServer is the perfect server manager for admins who use mods that are not ported to bukkit.

### What is a Server Wrapper?
Server wrappers are mods that do not modify the Minecraft server or its data files, but instead read its console output and supply console commands in order to add additional functionality. SimpleServer also wraps around the network traffic for minecraft, and thus acts as a proxy/tunnel as well.

### How do I use SimpleServer?
The most up-to-date instructions can be found in the README file, supplied in the download. Most users can simply download and unzip SimpleServer into their existing Minecraft server folder, run SimpleServer once to install default settings, and then run it again to start the server.

### Why can't users connect to my server?
First, make sure you [RTFM](http://en.wikipedia.org/wiki/Rtfm). If you don't correctly follow the installation instructions, it is your own fault. Second, verify that ipAddress=0.0.0.0 in simpleserver.properties. This setting is appropriate for almost all users (Yes that means you. Even if you think you need it, you don't. If you really needed it, you wouldn't be reading this FAQ. Believe me). Make sure that the port=##### specified in simpleserver.properties is forwarded for both your software firewall and your router firewall. Make sure that whitelist=false in simplserver.properties or all the users you wish to connect to your server are listed in simpleserver/white-list.txt (if whitelist=true). If these steps didn't work, tell someone.

### Why won't SimpleServer start automatically on Windows XP?
This is a known issue. Windows XP does not like how SimpleServer starts a process and hooks into its Input/Output stream. There is no known solution. Please invest in a Linux computer, a more recent version of Windows, or use a virtual machine.

### Why can't I issue commands in game?
Press the chat key first (standard is 'T').

## Settings
### How to make myself admin?
By default:
Just type the command `setgroup [PLAYER] 4` into the server console where `[PLAYER]` is your In-Game-Name.

To make yourself [OWNER] Rank:
Just type `setgroup [PLAYER] 5` into the server console where `[PLAYER]` is your In-Game-Name.

### The MineCraft Server seems to be running on IP 127.0.0.1 or port 25566?
This is correct and is how SimpleServer and other wrappers work. You and your users connect to SimpleServer and SimpleServer connects to the MineCraft Server. All connections are tunnelled through SimpleServer, which allows all its features to run. SimpleServer runs on port 25565 (the standard MineCraft port) to allow you to easily connect to it.

### I'm trying to change my server settings in server.properties, but it's not working?
To change the server properties you need to edit simpleserver.properties, not server.properties. This file is overwritten by SimpleServer to allow it to control the server features. SimpleServer will overwrite the max-players, server-ip, port, online-mode and other settings.

### I changed the setting ipAddress and now people can't connect?
Set it back to 0.0.0.0 - Which means anything that points towards SimpleServer Wrapper.

### Why do settings in the configuration files not stick?
After editing any SimpleServer configuration file, you have to type reload into the console, or /reload in minecraft (if you are an admin). This will reload the settings from all the text files

### Why is SimpleServer overwriting my settings in server.properties?
SimpleServer writes certain settings to server.properties based on their values in simpleserver.properties. It does this for two reasons:

* SimpleServer needs to enforce certain settings on the Minecraft server. Particularly the IP Address and port settings. SimpleServer tunnels network traffic for Minecraft, so when users connect to your server, they're actually connecting to SimpleServer, which communicates with the Minecraft Server for you. In order for users to not be able to evade SimpleServer's user management features, the IP Address needs to be bound to localhost/127.0.0.1. In addition, the port needs to be different from the default Minecraft port so that SimpleServer can bind on that port.
* Having all the most popular settings in simpleserver.properties allows users to easily modify their server settings without having to manage multiple properties files.

## Errors

### SimpleServer is not running properly / I am getting errors!
For quick support to problems, follow these steps:

1. Read the README file, it has a lot of useful information in how to set up SimpleServer.
2. Read this FAQ. It is compiled from questions already asked in the forum, and might answer your question.
3. Search the forum thread, chances are your question has already been asked. On the top left of the thread is a search box, [USE IT](http://dl.dropbox.com/u/5656107/searchthedamnthread.png)!
4. Go to [pastebin.com](pastebin.com) and paste your simpleserver.properties file, and the output from the command window onto separate pages.
5. Go to the SimpleServer forum topic. State clearly the problem you are having, what operating system you are using, the version of java you have, and the links you have to your files on pastebin.

### When starting the server it says "FAILED TO BIND TO PORT!"
This most likely is caused due to a unclean shutdown (or there really is a server already running on that port). Make sure you always use the `stop` command in the server console to stop SimpleServer.
To fix this, kill all java processes or restart your computer and try again.

### When I exit my terminal session, the server closes. How do I fix this ? 
Start screen with "screen -S minecraft". Then start the server (using launch.sh, etc.). Detach the screen by hitting Ctrl+a then d. Then you can logout. To get back to the server console, login and run screen with "screen -r minecraft".

### Java does not exist on 64-Bit Windows?
The 32-bit JRE does not properly register itself with 64-bit Windows. You can either add the JRE's path to your path variable (Advanced users only) or change launch.bat to:
<pre>
@echo off
"%ProgramFiles(x86)%\Java\jre6\bin\java.exe" -Xmx256m -Xms32m -jar SimpleServer.jar
pause
</pre>

### Error - 'java' is not recognised as an internal or external command
Either you do not have Java installed, or it is not in your PATH variable. This [forum thread](http://www.minecraftforum.net/viewtopic.php?f=10&t=160774) explains more about this and how to do it.

### What can I do if everytime someone tries to connect it takes several seconds before he spawns on the server?
This maybe is caused by the AddressFactory in SimpleServer. Try adding `disableAddressFactory=true` into your _simpleserver.properties_.

### Help! SimpleServer doesn't seem to be able to support colours. Hosting on a Mac.
Please note, Mac Users, TextEdit and a few other Mac Text editing software likes to default encrypt everything into "Western (Mac OS Roman)". To fix this, use Save As... and change the encoding at the bottom to UTF-8.

### I keep getting errors like: PlayerStream error handling traffic for xx.xxx.xx.xx (fffffffa)
1. Do you use the right SimpleServer version with the right minecraft server version?
SimpleServer works only with one or a few Minecraft versions which share exactly the same network protocol. Check the Minecraft version supported by your SimpleServer version in the forum thread and update/revert your server and client to that version!
If you are using the development version of SimpleServer - be sure to get the correct prerelease jars from MinecraftWiki!

2. Do you use some advanced mod which introduces new network packages on its own?
SimpleServer does not play very well with such mods and they can not work, unless explicitly specified or using the new official mod network packet format.

If you are **1000%** sure that you are using the correct Minecraft server and client versions with your SimpleServer **and** it does not even work on a fresh new server without any mods **THEN AND ONLY THEN** it might be a bug in SimpleServer and you should consider filing a bug report.

## Mods/Plugins

### Can I install Plugins?
As SimpleServer is a wrapper program, it does not directly use plugins. All the features available are based off the actual features of the vanilla MineCraft server. However, in using the "alternateJarFile=" setting in simpleserver.properties other modding systems can be used, such as Bukkit and hMod and it's variants. 

### I'm trying to use SMP API!
SMP API is no longer being developed, is is out of date, and won't work. If you want mods, try Bukkit or hMod.

### Does SimpleServer work with Bukkit?
Yes, there is an entire section on this topic: [[Bukkit]]

### Does SimpleServer work with other mods?
Yes, most mods based on ModLoaderMP and some others are supported. Some of them are listed [[here|Mods]].

### How do I use SimpleServer with hMod/other?
For most server mods such as Bukkit, hMod, etc you should first verify that the mod is working correctly by itself. Once you verify that the mod itself is working, install SimpleServer as instructed in README and before completing the final step (of starting the server) set "alternateJarFile=SERVERMOD.jar" in simplserver.properties where SERVERMOD.jar is replaced by the Mod jar file. For example, if your server mod application is called bukkit.jar, set alternateJarFile=bukkit.jar