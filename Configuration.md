## Options
see [[simpleserver.properties]]

## Permissions
see [[permissions.xml]] guide

## Convenience
### give-alias-list.txt
In this file you find the list of aliases you can use when you issue the **!give** or **!giveplayer** command. This list should already include most of the stuff you might like to have, but if it is missing something, you can add an entry by appending a line of the form
`aliasname=ItemOrBlockID` where aliasname is the name you want to use and ItemOrBlockID is a valid ID of a giveable block or item (you can find all the values [here](http://www.minecraftwiki.net/wiki/Data_values))

### kit-list.txt
Sometimes you might notice that you or your players need a whole set of items regulary to accomplish a task. Such item sets can be specified in this file. This file might look a bit complicated, but it's rather simple - a kit consists of a line in the form:
`kitname=groups|itemID:amount|itemID:amount|...`

the part called groups shall contain a group list as found in the permissions.xml. It says which groups are allowed to get the kit. What follows is the list of items and their amounts a player gets when demanding this kit. You can find the item IDs in the Minecraft Wiki or give-alias-list.txt.

## Customization

### helptext.txt
If you are using custom mods or offering special features, you might like to inform new players about it. In this file you can add some text which is displayed additionally to players who issue the **!help** command (normally it just shows the available commands).

### rules.txt
Your server certainly has some rules, like no griefing, etc.
You can write it down in this file and players can see it when they use the **!rule** command.

### motd.txt
The Message Of The Day (MOTD) is something the server displays to every player on every login. You might like to put some fresh news concerning your server here and update it regulary. This message is also shown when the command **!motd** is used.

### language.properties
If the main conversation language on your server is not English, you might like to display messages in your preferred language. In this file you find some messages for different situations. Feel free to replace the English text on the right, so that the message will be shown translated to your players. In the future we might extend the list of translateable messages.