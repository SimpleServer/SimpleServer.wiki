## About colors
There are 16 colors supported in minecraft chat. By inserting a color escape code (§ and the specific color code), all characters afterwards appear in the selected color. The following table shows the aviable colors:

|    Color   | Color Code | Hex Color |
|:-----------|:----------:|:----------|
| BLACK      | 0          | #000000   |
| DARK_BLUE  | 1          | #0000aa   |
| DARK_GREEN | 2          | #00aa00   |
| DARK_CYAN  | 3          | #00aaaa   |
| DARK_RED   | 4          | #aa0000   |
| PURPLE     | 5          | #aa00aa   |
| GOLD       | 6          | #ffaa00   |
| GRAY       | 7          | #aaaaaa   |
| DARK_GRAY  | 8          | #555555   |
| BLUE       | 9          | #5555ff   |
| GREEN      | a          | #55ff55   |
| CYAN       | b          | #55ffff   |
| RED        | c          | #ff5555   |
| PINK       | d          | #ff55ff   |
| YELLOW     | e          | #ff5555   |
| WHITE      | f          | #ffffff   |

The default color is white and is reset to white on every new line of the chat.
So for example ```§5Test``` will result in the string ```Test``` displayed in purple.

More information to colors can be found under [http://wiki.vg/Chat](http://wiki.vg/Chat)
## Colors in SimpleServer
In SimpleServer we provide an easy way to use colors as developper for output to players.

### Get Color Codes
There is an [enum](https://github.com/SimpleServer/SimpleServer/blob/master/src/simpleserver/Color.java) ```Color``` in the package ```simpleserver``` that translates from a color given as text (The first column in the table above) to the according color code. E.g. ```Color.RED``` becomes ```§c``` in string outputs.

Please note, Mac Users, TextEdit and a few other Mac Text editing software likes to default encrypt everything into "Western (Mac OS Roman)". To fix this, use Save As... and change the encoding at the bottom.

### Common Color Codes in SimpleServer
We use the following color codes for different kind of messages:

* ```WHITE```
    -- Default
* ```RED```
    -- Errors making the execution impossible. (E.g. wrong number of arguments for commands)
* ```GRAY```
    -- Server and Player status or additional informations.
* ```YELLOW```
    Player joins or leaves

Moreover every playername is colored according to the color specified in [[permissions.xml|Permissions.xml]] as chat color of his group. Please try to use the same coloring scheme for your own commits to SimpleServer.

## Message wrapping
SimpleServer wraps each sent message if the option `msgWrap` is set to `true`. The wrapping tries to choose whitespaces as wrappoints and does not split words if it's not necessary. Wrapping happens at least after 60 characters. (including color codes)

If you use bukkit with SimpleServer it is possible that messages are wrapped by both SimpleServer and bukkit. Since bukkit performs hardwraps after a certain amount of characters it interfers with the wrapmethod of SimpleServer and you have to disable SimpleServer wrapping by setting `msgWrap=false` in _simpleserver.properties_.

## Send Messages
In the class ```Player``` we have some methods to send a message to the player represented through a specific Player Object. These are:

* ```addMessage(String message)``` 
    -- adds ```message```on a new line to the chat of the player.
* ```addMessage(Color color, String message)``` 
    -- adds ```message``` colored by ```Color color```
* ```addMessage(String format, Object... args)``` 
    -- adds ```String.format(format, args)```
* ```addMessage(Color color, String format, Object... args)``` 
    -- adds ```String.format(format, args)``` colored by ```Color color```

The idea is to pass all variable elements of a chat message with the optional ```args``` parameter. The use of _varargs_ allows passing multiple arguments separately instead of having to build an array manually.
Moreover colors should always be set by using the parameter ```color``` of the methods mentioned above and not by manually inserting a color escape sequence to the message.

### Allowed Characters
Note that by far not every character of UTF-8 is supported in the minecraft chat. You can only use the following characters in Chat messages:

```" !\"#$%&'()*+,-./0123456789:;
<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\]^_abcdefghijklmnopqrstuvwxyz
{|}~⌂ÇüéâäàåçêëèïîìÄÅÉæÆôöòûùÿÖÜø£Ø×ƒáíóúñÑªº¿®¬½¼¡«»"```

Other characters could cause the player to disconnect and the client to die.