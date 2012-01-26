**NBT** is a format developed by Mojang and is used to store various things including player data, some world data and SimpleServer's *simpleserver.dat* file.

### Using SimpleServer's NBT command-line utility
The utility can be used from the command-line as follows:
```
java -jar SimpleServer.jar nbt 
```

#### Keys
Most of the commands use keys to specify tags. Keys are simply period- or slash-seperated lists of tag names and indexes. The key for the current y-coordinate of a player would for example be `Pos.1`  

#### Reading files
```
java -jar SimpleServer.jar nbt <file> [read <key>]
```

This command shows a textual representation of the specified file or tag.

#### Setting values
```
java -jar SimpleServer.jar nbt <file> set <key> <value>
```

This command tries to set the value of a key. Look at the tag list further down this page for the proper value format.


#### Adding tags
```
java -jar SimpleServer.jar nbt <file> add [<name> <type>] [<value>]
```

This command adds a tag to an existing list or compound tag. The `name` and `type` arguments are only used for the later.

### Tag types (and proper value input)
* Byte (either decimal or "0x" prefixed hexadecimal)
* Short
* Int
* Long
* Float
* Double
* Array (a series of two-digit hexadecimal bytes)
* String
* List (can't be set directly)
* Compound (can't be set directly)

### Using a NBT Editor

An easier way to edit the NBT format files would be to use [NBTedit](http://www.minecraftforum.net/topic/6661-nbtedit/) or [NBTExplorer](http://www.minecraftforum.net/topic/840677-nbtexplorer/). Both of them have the same capability where the only difference is that NBTExplorer is useful in editing multiple files at once as it views each folder and NBT file in "tree" view. Mac and Linux users can use [Mono](http://www.mono-project.com/) (roughly 200-30MB) to run NBTedit/NBTExplorer. To launch open up Terminal or the like and type:
```
mono <Location of NBTedit/NBTExplorer>
```

** I know there is [NEINedit](http://www.minecraftforum.net/topic/63854-neinedit-nbt-editor-for-mac-os-x/) for Mac OS X, but there is a problem where it does not save the edited NBT file. So I strongly advise to use [Mono](http://www.mono-project.com/).

### Links
* [Specification](http://wiki.vg/NBT)
* [Java library](http://jnbt.sourceforge.net/)
* [python library](https://github.com/twoolie/NBT)