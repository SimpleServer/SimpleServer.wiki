## General
**To enable event processing, you have to set ``enableEvents`` to ``true`` in the simpleserver.properties!**

SimpleServer now includes an event scripting system, which allows to execute various actions which are triggered by a player for example by walking on a specified coordinate. This is accomplished by specifying a new element in the config.xml which looks like this:

```xml
<event name="event1" coordinate="10,65,14" interval="5" allow="3+">
  (event code)
</event>
```

### Accepted attributes
* **name** (required!) = A unique name identifying this event.
* **coordinate** = The coordinate in "x,y,z" format, which triggers the event. Only required for walk-on and right-click hook.
* **dimension** = if set, specifies name of the dimension (default = "Earth")
* **interval** = if present, the event will be only triggered once in the specified number of seconds (cooldown/timeout). Useful to prevent spamming by keeping standing on a coordinate event
* **allow** = if present, the event will only be triggered by a player with the specified permissions
* **disabled** = if present and not false, the event will not get triggered by any player (by clicking or walking)
* **value** = arbitrary string data bound to this event (explained later)
* **type** = valid values are "plate" and "button". As plate the event is triggered by running onto it, as button by right-clicking the block on that coordinate. Replaces ``isbutton`` (because it was confusing) **UPCOMING FEATURE**

The contained script code is optional as well. So a minimal event is just ``<event name="event1" />``.

**Note that coordinate, dimension, interval, allow and isbutton only work for events which you place in the landscape to run on or click on it. It has no effect for other ways of event invocation.**

## Simple usage (non-programmers)
There are a few direct interactions with Minecraft which are possible with events. In the following definitions note that **#PLAYER** will be replaced by the name of the triggering player, or you can apply the action to someone else, using a fixed name.

### Teleport
``
teleport player destination
``

The destination can be:

* a coordinate (x,y,z - form)
* a player name
* a waypoint

### Say
``
say player "some string"
``

The quoted text will be displayed to the player.

### Broadcast
``
broadcast "some string"
``

The quoted text will be displayed to all players on the server.

### Give
``
give player item [amount]
``

The item can be either an item id or a item name as used by the simpleserver in-game give command.
The amount value is optional and set to 1, if not specified.

### execcmd
```
execcmd command with arguments
execcmd gamemode 0
```

Executes a command as if the player would have entered it himself, but ignores any permissions. So you can for example make 2 events which put players into creative/survival mode, disregarding their group.

### Usage example
```xml
<event name="testevent" coordinate="10,64,10" interval="60" allow="3+">
  give #PLAYER cobblestone 60
  teleport #PLAYER 0,0,0
  say admin "Someone used the cobblestone spawner!"
</event>
```

This event can be used once a minute and would be triggered by a player within group 3 or above who walks on the given coordinate. It gives the player 60 cobblestone, teleports him to 0,0,0 and tells the player with the name admin, that someone used it.

This example is not very useful, but shows all the basic stuff you can do without digging further into it.

**By the way, if you have trouble finding the right coordinates, use the ``/addevent NAME`` command within the game. It will add a dummy event without code, just with the name and coordinate of the block you're standing on, to the config.xml.**

## Event scripting concept (for programmers ONLY)
**Only read on, if you have experience with programming.** The following section will go in detail about the whole scripting system and the possibilities it offers. _If you need some motivation to read through this or want to see some code in action, look at the [Examples](#examples)._

### General concept
Events are much more than the simple triggers described above. An event rather has to be seen as a **hybrid code storage, global variable and the optional trigger binding to call that code**. That is the reason why coordinate is optional - you can also have events just used as value or code storage. The code within events can be called from other events, this way you can create a kind of subroutines.

### How it works
After a player successfully triggers an event, an interpreter thread is run for it. All subroutines (event code calls) are run in the same thread. The depth of subroutines is limited, as recursion is not encouraged to prevent a huge memory footprint.

There is no intermediate parse tree created. The interpreter thread just strips all the whitespace, other than the whitespace within strings in double quotes. Then, the code is split by newlines and semicolons (which are optional) to separate commands and executed in order, after all variable names of the current line are replaced by the corresponding value (like in shell scripts).

### Special events
There are a few event names which are automatically run by the server if something happens:

* **onServerStart** = This event is run when the server starts up
* **onPlayerConnect** = Is run when a player connects (that player is passed as the triggering player)
* **onPlayerRespawn** = Is run when a player respawns (that player is passed as the triggering player)

### Player command hooks
You can also bind an event to an existing or new player command, to create some kind of macro. All passed arguments will be put onto the stack of this event. Example:

```xml
<command name="test" alias="test2" event="testCommand" />

<event name="testCommand">
set '#name #POP
if #name null eq
  set '#name #PLAYER
endif

push "Hello" #name .. "!" .
say #PLAYER #POP
execcmd gps
</event>
```

So if a player issues ``/test`` or ``/test2`` without arguments, he will be greeted and shown his coordinates. If the player issues e.g. ``/test foobar``, foobar is the top element of the stack (they are popped in the order they are passed, for convenience), so _foobar_ is written instead of the player name. **So this is more or less a generic "command line interface" to call arbitrary events, which in turn can be used to automate some other player commands.**

### Area hooks
If you have some action you want to be executed which can not be bound to a single point, rather than making lots of events, create an area as usual and then bind the event code to be executed to either the ``onenter`` or the ``onleave`` attribute.

For example: you want to designate an area where players are switched into creative mode and back to survival when they leave it, without forcing them to enter commands:

```xml
<dimension name="Earth">
   <area name="A" start="0,0,0" end="32,127,32" onenter="creativeOn" onleave="creativeOff" />
</dimension>

<event name="creativeOn">
    push "Entering creative area:" #POP ..
    say #PLAYER #POP 
    execcmd gamemode #PLAYER 1
</event>

<event name="creativeOff">
    push "Leaving creative area:" #POP ..
    say #PLAYER #POP 
    execcmd gamemode #PLAYER 0
</event>
```

As you can guess from the code, the name of the triggered area is put onto the event thread stack when the event is called. The rest should be self-explanatory..

### Variables
Global, permanent variables are stored within the value-attribute of an event. Other than this, there are also event-scope (local) variables, online-player-scope variables (current player who triggered the event) and the thread-scope data stack. All of these are not permanent and only exist in the specific context. **The prefixes for the variable scopes are $ for global variables (events), @ for player variables and # for local variables**. The thread stack can be used for passing arguments to calls of subroutines or as a general purpose stack and is only accessed passively by using the push command and the special #POP variable. You can use variables without declaration. Reading unset variables returns "null", Setting a variable also creates it. An exception are global variables, which are bound to events in the xml file and are **not** generated automatically.

What is also important to know is that **variables are weakly typed** and are all stored in string representation. There are facilities to use them as booleans or integer numbers and if an invalid value is passed, it will be replaced by a zero value of the correct data type. The benefit is that one can hack together scripts very fast, the drawback is that one has to be **very careful** when stuff is getting more complicated.

There are some **special local variables** which are bound to some special and enviroment values and can not be overwritten:

* **#PLAYER**: The name of the player who triggered the event / player name passed to a subroutine.
* **#EVENT**: The name of the current event executed.
* **#THIS**: Same as above, but with $ prefix (to use with set)
* **#VALUE**: The value stored in the current event.
* **#CURRTIME**: The current system time (_System.currentTimeMillis()_)
* **#COORD**: The coordinate of the current event (or null if not present)
* **#POP**: The top element on the thread data stack (consuming, null if empty)
* **#TOP**: The top element on the thread data stack (non-consuming, null if empty)
* **Color codes (like #RED,#GREEN,#BLUE)**: Evaluate to the corresponding color code

### The language
The whole thing is designed to be small, dynamic and useful, not safe or maintainable. If you don't take care, you **can** bring the whole server down, even though there are taken some measures to prevent it. So it is important to understand the language first.

Everything is just a string, with some strings at some places having special meanings. Double quotes make the parser leave the whitespace, a single quote (') before a variable makes the parser ignore a variable name to prevent the replacement with a corresponding value. A prefix ($, @ or #) makes a string a variable, at the beginning of the line a string is seen as a command and within expressions some strings are seen as operators. The expression evaluation is in postfix notation and evaluates on a simple stack. All tokens left are seen as string literals, unless the semantic of some operator makes an implicit conversion.

_The language is mainly just a stack-based language with shellscript-like variable evaluation, PHP-like typing, assembler-like function calling and with custom variable scoping and possible world interactions. It may be the worst language ever created, but it works ;)_

## Commands
Commands are the keywords which can be used as the beginning of a line. All of these are used for interaction with the world, changing state (variables) and program flow.

* ``varname`` means a value which can be interpreted as variable name ( -> with scope prefix )
* ``intval`` means a value which can be interpreted as an integer.
* ``strval`` means that a command accepts double-quoted strings, variables containing such strings or escaped variables (leading single quote).
* ``postfixexp`` means that a command accepts an expression in postfix notation (see next section), which implies that it can also be any single value (which is a valid expression for itself).

### Program flow
#### if
**Form:**

```
if postfixexp
  ...
[else
 ...
]
endif
```

**Example:**

```
if #PLAYER admin eq
  say #PLAYER "Hello, master!"
else
 say #PLAYER "You are not my master..."
endif
```

The expression after the if gets evaluated. If the resulting value is true (i.e. not false, empty string, null or 0), the code block is executed. If an else code block is present, it will be executed if the condition is false.

#### while
**Form:**

```
while postfixexp
 ...
endwhile
```

**Example:**

```
while #i 10 lt
  say #PLAYER #i
  set '#i #i 1 +
endwhile
```

As long as the expression given evaluates to a true-ish value, the code within will be executed.

#### break
**Form:** ``break``

Works as expected - breaks out of a loop.

#### continue
**Form:** ``break``

Works as expected - starts a new iteration of the loop (with new condition evaluation).

#### return
**Form:** ``return``

Works exactly like return in a void java function and just leaves an event.

#### run
**Form:** ``run strval [strval]``

**Example:** ``run mySubroutine`` | ``run warpHimAway #PLAYER``

Runs the script of the given event (WITHOUT prefix!) as a subroutine of current event in the same thread. The second optional argument is the playername (to set the context). If you need to pass anything else, use push (as the thread stack is shared).

#### launch
**Form:** ``launch strval [strval]``

**Example:** ``launch backgroundEvent``

Works like above. Difference: The event is started in a seperate thread. **The stack content passed is a clone, not interfering with the stack of the parent event!**

#### sleep
**Form:** ``sleep intval``

**Example:** ``sleep 2000`` | ``sleep $sleeptime``

Delays the execution of the event by the given amount of milliseconds. (_Thread.sleep(...)_)

### Variable manipulation
#### set
**Form:** ``set varname postfixexp``

**Example:** ``set '#counter 10``

Arguments are obviously a variable name and a value to be assigned.

#### set (multiple assignment)
**Form:** ``set var1 var2 to postfixexp``

**Example:** ``set '#a '#b to 1 2 3 4 *``

**Effect:** Sets ``#a`` to ``1`` and ``#b`` to ``[2,12]``

Set also allows multiple assignment, if you specify multiple variables and seperate them from the value stack with the ``to`` keyword. Set behaves in the following way:

1. If the number of values of the stack matches the number of variable names, they will be assigned accordingly.
2. If there are more variables than values given, the **variables lacking a value will be set to ``null``**.
3. If there are more values than variables given, the last variable will be assigned **an array, containing all the remaining values** (as seen in the example).

#### inc
**Form:** ``inc var``

**Example:** ``inc '#i``

Increments a variable (treats it as a number) - works like ++ in Java, etc., convenient form for ``set '#i 1 +``.

#### dec
**Form:** ``dec var``

**Example:** ``dec '#i``

Decrements a variable (treats it as a number) - works like -- in Java, etc., convenient form for ``set '#i 1 -``.

#### push
**Form:** ``push postfixexp``

**Example:** ``push world ; push hello ; push #POP #POP ..``

**Effect:** Pushes "world" to the stack, pushes "hello" to the stack, pushes "hello world" to the stack by taking the two words from the stack and applying string concatenation.

Pushes some value or expression to the thread stack. It can be used for preparing strings for say or to pass arguments to subroutines (Assembler-style).

### Minecraft world interaction
#### broadcast
**Form:** ``broadcast strval``

**Example:** ``broadcast "Now its time for our XYZ!"``

The passed string will be shown to all players as a server message.
 
#### say
**Form:** ``say strval strval``

**Example:** ``push "Hello," #RED . #PLAYER .. ; say #PLAYER #POP``

**Effect:** the player (here: notch) sees the message: ``Hello, notch`` (notch written in red)

The first string is used as a player name, the second string as the message. Shows the message to the specified player.

#### give
**Form:** ``give strval|intval [intval]``

**Example:** ``give notch wood 60 ; give notch 1``

**Effect:** Gives notch 60 pieces of wood and 1 piece of stone.

The arguments are **player**, **itemid** or **itemname** and the optional **amount**. It gives the requested item to the specified player.

#### teleport
**Form:** ``teleport strval strval``

**Example:** ``teleport notch 10,64,10 ; teleport jeb notch ; teleport foobar '$someevent``

**Effect:** Teleports notch to the given coordinates, then teleports jeb to notch. Afterwards foobar gets teleported to the position of the event someevent.

The arguments are the **player** to be teleported and the **destination**. The destination may be a **player**, **coordinate**, a **waypoint** or **eventname** (escaped, with prefix).

All these except of waypoints are rough coordinate based and do not preserve the players orientation or exact (floating point) position. Waypoints work as expected (-> if you need precision, use waypoint position markers)

#### execcmd
**Form:** ``execcmd ...``

**Example:** ``execcmd gamemode 0``

**Effect:** Puts the current player into survival mode.

The execcmd command passes everything that follows as a command to be executed by the current #PLAYER. **This overrides the command permissions, so if you just write ``execcmd stop``, any player triggering that event could stop the server, even though the stop command is normally not accessible at all! Use if-expressions with the getgroup operator to establish event permission checks!**

#### execsvrcmd
**Form:** ``execsvrcmd ...``

**Example:** ``execsvrcmd setgroup #PLAYER 5``

See above. Difference: the command is not run by the player, but as a server command (like from the server console). This way you can use some commands which refuse to work otherwise (e.g. example above, setting a player's rank higher than he would be able to, even with the command permissions).

#### npc **UPCOMING FEATURE**
**Form:** ``npc strval strval intval intval intval``

**Example:** ``npc Salesman saleScript 10,64,20``

Spawn an NPC bot. The first argument ist the bot's player name (in the game it has the prefix npc, so ``Salesman`` becomes ``npcSalesman``), the second argument is the callback event function (more about npc callbacks <a href="#npcs">here</a>), the last arguments are the coordinates to spawn the bot on. The bot spawns in creative mode as default.

#### npckill **UPCOMING FEATURE**
**Form:** ``npckill strval``

**Example:** ``npckill Salesman``

Logs out an NPC bot, if he is logged on. The argument is the bot name as given in the npc spawning command above.

###Various commands
#### rem
**Form:** ``rem ...``

**Example:** ``rem This is some comment text``

Introduces a comment line (**rem**ark). Anything after it is just ignored. Should be familiar to former BASIC programmers.

#### print
**Form:** ``print strval``

**Example:** ``print "I'm here!"``

**Effect:** Output on the console like: ``L1@event123 msg: I'm here!``

Prints a string value to the console, also printing the current event and line. It is meant for debugging your scripts.

## Postfix expression operators
The scripting language uses postfix expressions for two reasons:

* easy to implement
* no ambiguity (no precedence or parantheses necessary)

So instead of writing ``(3+4)*2`` you write ``3 4 + 2 *``. At first it may seem strange, but it's quite fast to get accustomed to it. Here is a list of operators which are understood. Some of them work more like things you could also have implemented as a command, but are integrated as stack operators to be more combinable. The following list shows most of them, but the only complete reference is the SimpleServer source...

<table>
  <tr>
    <th>Name</th><th>Arguments</th><th>Description</th><th>Example</th>
  </tr>
  <tr><td>not</td><td>1</td><td>Inverts a boolean value</td><td>true not -> false</td></tr>
  <tr><td>and</td><td>2</td><td>AND on 2 boolean values</td><td>true false and -> false</td></tr>
  <tr><td>or</td><td>2</td><td>OR on 2 boolean values</td><td>true false or -> true</td></tr>
  <tr><td>+</td><td>2</td><td>Adds 2 values (numeric)</td><td>true 1 + -> 2</td></tr>
  <tr><td>-</td><td>2</td><td>subtracts second pushed value from first</td><td>5 2 - -> 3</td></tr>
  <tr><td>*</td><td>2</td><td>multiplies 2 values</td><td>5 2 * -> 10</td></tr>
  <tr><td>/</td><td>2</td><td>divides first pushed value by the second</td><td>10 2 / -> 5</td></tr>
  <tr><td>%</td><td>2</td><td>mod operator for division of first pushed value by the second</td><td>8 3 % -> 2</td></tr>
  <tr><td>rand</td><td>1</td><td>Takes the (exclusive) upper bound, puts a random integer between 0 and n-1 back.</td><td>10 rand -> 7</td></tr>
  <tr><td>eq</td><td>2</td><td>Checks for equality (any data, compared as string)</td><td>true 1 eq -> false</td></tr>
  <tr><td>lt</td><td>2</td><td>Less-than on 2 numeric values (1st pushed &lt; 2nd pushed)</td><td>2 true lt -> false</td></tr>
  <tr><td>gt</td><td>2</td><td>Greater-than on 2 numeric values (1st pushed &gt; 2nd pushed)</td><td>2 true gt -> true</td></tr>
  <tr><td>int</td><td>1</td><td>Takes any value and pushes back the explicit converted integer form</td><td>foobar int -> 0 | true int -> 1</td></tr>
  <tr><td>bool</td><td>1</td><td>Takes any value and pushes back the explicit converted boolean form</td><td>foobar -> true | null -> false | 0 -> false</td></tr>
  <tr><td>evalvar</td><td>1</td><td>Takes a string containing a variable name (with prefix) and pushes back it's value.</td><td>'$topscore evalvar -> 123</td></tr>
  <tr><td>.</td><td>2</td><td>merges 2 strings</td><td>hello world . -> "helloworld"</td></tr>
  <tr><td>..</td><td>2</td><td>merges 2 strings (with space in between)</td><td>hello world .. -> "hello world"</td></tr>
  <tr><td>isempty</td><td>1</td><td>Returns whether a value is not an empty string (equals: var "" eq)</td><td>"foobar" empty -> false</td></tr>
  <tr><td>length</td><td>1</td><td>Returns the length of a string</td><td>"foobar" length -> 6</td></tr>
  <tr><td>getgroup</td><td>1</td><td>Returns the group ID of a player</td><td>admin getgroup -> 4 | nosuchplayer getgroup -> -1</td></tr>
  <tr><td>totime</td><td>1</td><td>Convert a millisecond integer to a time string.</td><td>282776435 totime -> "3d 6h 32m 56s 435ms"</td></tr>
  <tr><td>dup</td><td>1</td><td>Duplicates an item on the stack</td><td>foo dup -> foo, foo</td></tr>
  <tr><td>drop</td><td>1</td><td>Drops an item on the stack (e.g. discarding results)</td><td>bar drop -> (nothing put back)</td></tr>
  <tr><td>flip</td><td>2</td><td>Flips last 2 items on the current expression stack.</td><td>a b flip -> b, a</td></tr>
  <tr><td>Anew</td><td>0</td><td>Create a new empty array</td><td>Anew -> []</td></tr>
  <tr><td>Acreate</td><td>1-n</td><td>Create an array from given string values on the stack. Last argument shall be the number of items to be read.</td><td>a b c d e 5 Acreate -> [a,b,c,d,e]</td></tr>
  <tr><td>Apush</td><td>2</td><td>Takes an array and a value and returns an array with this value at the end.</td><td>[a,b,c] d Apush -> [a,b,c,d]</td></tr>
  <tr><td>Apop</td><td>1</td><td>Removes last element from given array. Does nothing, if empty.</td><td>[a,b,c,d] Apop -> [a,b,c]</td></tr>
  <tr><td>Ainsert</td><td>3</td><td>Inserts an element into the array. If the index is invalid, does nothing.</td><td>[a,c] 1 b Ainsert -> [a,b,c]</td></tr>
  <tr><td>Aremove</td><td>2</td><td>Removes an element from the array.</td><td>[a,b,c] 1 Aremove -> [a,c]</td></tr>
  <tr><td>Asize</td><td>1</td><td>Returns the array size.</td><td>[a,b,c] Asize -> 3</td></tr>
  <tr><td>Aisempty</td><td>1</td><td>Returns whether the array is empty.</td><td>[a,b,c] Aisempty -> false</td></tr>
  <tr><td>Aget</td><td>2</td><td>Get the item at given index. null if not set.</td><td>[a,b,c] 1 Aget -> b | [a,b,c] 4 Aget -> null</td></tr>
  <tr><td>Agetlast</td><td>1</td><td>Get last item of array.</td><td>[a,b,c] Agetlast -> c | [] Agetlast -> null</td></tr>
  <tr><td>Ajoin</td><td>2</td><td>Joins the array to a string, seperating the items by a delimeter.</td><td>[a,b,c,d,e] ":" Ajoin -> a:b:c:d:e</td></tr>
  <tr><td>Hnew</td><td>0</td><td>Creates an empty hash</td><td>Hnew -> {}</td></tr>
  <tr><td>Hcreate</td><td>1-n</td><td>Create a hash from given mappings. Last argument shall be the number of pairs to be read.</td><td>a b c d 2 Hcreate -> {a:b,c:d}</td></tr>
  <tr><td>Hput</td><td>3</td><td>Put a mapping into a hash. Key mustn't be null or empty.</td><td>{} a 1 Hput -> {a:1}</td></tr>
  <tr><td>Hget</td><td>2</td><td>Get a value from the hash.</td><td>{a:b} a Hget -> b | {a:b} c Hget -> null</td></tr>
  <tr><td>Hremove</td><td>2</td><td>Remove an element from the hash.</td><td>{a:b,c:d} Hremove c -> {a:b}</td></tr>
  <tr><td>Hcontainskey</td><td>2</td><td>Return whether the hash contains a given key.</td><td>{a:b} a Hcontainskey -> true</td></tr>
  <tr><td>Hcontainsvalue</td><td>2</td><td>Return whether the hash contains a given value.</td><td>{a:b} b Hcontainsvalue -> true</td></tr>
  <tr><td>Hisempty</td><td>1</td><td>Return whether the hash is empty.</td><td>{a:b} Hisempty -> false</td>
  <tr><td>Hsize</td><td>1</td><td>Return the hash size.</td><td>{a:b,c:d} Hsize -> 2</td></tr></tr>
  <tr><td>Hkeys</td><td>1</td><td>Return all the keys from the hash in an array.</td><td>{a:b,c:d} Hkeys -> [a,c]</td></tr>
  <tr><td>Hvalues</td><td>1</td><td>Return all the values from the hash in an array.</td><td>{a:b,c:d} Hkeys -> [b,d]</td></tr>

  <tr><td><strong>UPCOMING FEATURES</strong></td></tr>
  <tr><td>Acontains</td><td>2</td><td>Returns whether that value is stored in array or not.</td><td>[a,b,c] b Acontains -> true | [a,b,c] d Acontains -> false</td></tr>
  <tr><td>Aexplode</td><td>1</td><td>Inversion of Acreate - pushes all the elements onto the stack (useful for multiple assignment)</td><td>[a,b,c] Aexplode -> a b c</td></tr>
  <tr><td>getplayers</td><td>0</td><td>Array of current players on server.</td><td>getplayers -> [foo,bar]</td></tr>
  <tr><td>isinarea</td><td>2</td><td>Returns whether a specified player is located within a specified area.</td><td>foo shop isinarea -> true</td></tr>
  <tr><td>getcoord</td><td>1</td><td>Get coordinates of the player in an array.</td><td>herobrine getcoord -> [10,64,20]</td></tr>
<!--
  <tr><td>name</td><td>amount</td><td>Description</td><td>Example</td></tr>
-->
</td></tr>

</table>

<a name="npcs" />
## NPC bots **UPCOMING FEATURE**
A new feature of the event system are the NPC bots. **These are quite experimental at this stage, so it might often not work as expected and is more or less limited. In the next releases it should become more stable...**

The idea is to enable the creation of more or less generic, permanent, event-programmable NPCs in the game. The main reason of this was the possibility to (**finally!**) make a finance system possible without using mods!

The invocation and destruction syntax for a bot is shown in the commands section. What you need for a bot to work is also some program logic, i.e. the callback event. This event is called, if something happens to the bot. The passed parameters are:

* **the bot name**
* **the trigger**
* (optional) **trigger-specific parameters**

The name is given so that you can use the same event for different bots of the same type and you can know who's who. Also the #PLAYER variable is set to the player standing nearest to the bot. The triggers are:

### login
Triggered at the bots creation.

### logout
Triggered as the bot disconnects. (e.g. by npckill)

### collect
Triggered, when the bot picks up something (technically, when you see the pick-up animation by the bot of some items you threw on the ground in front of him).

additional passed parameters are:
* itemid
* count
* metadata

### A dummy bot callback function

To understand how the callback function is called, here a dummy bot, just printing out all passed data.

```xml
    <event name="dummybot">
      say #PLAYER "NPC event called!"
      set '#name #POP
      set '#trigger #POP

      push "Bot name:" #name .. "Trigger:" .. #trigger ..
      say #PLAYER #POP

      say #PLAYER "Additional parameters:"
      set '#a #POP
      while #a null eq not
        say #PLAYER #a
        set '#a #POP
      endwhile
  </event>
```

<a name="examples" />
## Examples
### Checkpoints
```xml
    <event name="adv_check0" coordinate="34,63,55"/>
    <event name="adv_check1" coordinate="30,63,56">
        set '$adv_save 1
        say #PLAYER "Checkpoint saved!"
    </event>
    <event name="adv_check2" coordinate="25,63,60">
        set '$adv_save 2
        say #PLAYER "Checkpoint saved!"
    </event>
    <event name="adv_check3" coordinate="21,63,64">
        set '$adv_save 3
        say #PLAYER "Checkpoint saved!"
    </event>
    <event name="adv_finish" coordinate="17,63,70">
        if $adv_player "" eq not
          set '$adv_player ""
          set '$adv_save null
          say #PLAYER "Congratulations, you did it!"
        endif
    </event>
    <event name="adv_player"/>
    <event name="adv_save"/>
    <event name="adv_start" coordinate="34,63,55">
        if $adv_player "" eq
          set '$adv_player #PLAYER
          set '$adv_save 0
          say #PLAYER "Welcome, dear player!"
        else
          if $adv_player #PLAYER eq not
            say #PLAYER "Someone else is inside, come back later!"
          endif
        endif
    </event>
    <event name="adv_wp2check">
        push '$adv_check $adv_save .
        teleport #PLAYER #POP
    </event>
    <event name="onPlayerRespawn">
        if #PLAYER $adv_player eq
          sleep 1000
          run adv_wp2check #PLAYER
        endif
    </event>
```

This one is quite straight forward and is build around a kind of "reflection" (combining a common prefix with an index to access a specific variable/event).

 When a player passes the starting point, he is saved as the current adventurer. Until he's done he will always be transported back to the last passed checkpoint. After a player is finished, the adventure dungeon is open for the next player.

This example code still has some loopholes, which you can fix as an exercise ;)

### A race with highscore
Just change the coordinates to your liking and try it out!

```xml
    <event name="raceend" coordinate="461,73,300" interval="2">
        push #GREEN "Current Highscore: " . #VALUE int . ms ..
        say #PLAYER #POP

        if @starttime int 0 eq
          say #PLAYER "Go back to the start to challenge the score!"
          return
        endif

        set '#time #CURRTIME @starttime - 
        push #YELLOW "Your time:" . #time .. ms ..
        say #PLAYER #POP

        if #VALUE int 0 eq #VALUE int #time gt or
          set #THIS #time
          push #RED "Congratulations, new high score!" .
          say #PLAYER #POP
        endif

        set '@starttime 0
    </event>
    <event name="racereset" coordinate="461,73,300" isbutton="true">
        set '$raceend 0
        say #PLAYER "Score reset!"
    </event>
    <event name="racestart" coordinate="448,72,290" interval="1">
        set '@starttime #CURRTIME
        say #PLAYER "READY, SET, GO!!!"
    </event>
```

Here an improved version, maintaining a variable size list of the top N players and their times.. just replace ``raceend`` with:

```xml
    <event name="raceend" coordinate="461,73,300" interval="2">
      rem Size of the highscore table! Modify to your liking:
      set '#maxscores 5

      rem Pretty-print the current highscore table:

      push #GREEN "Highscores:" .
      push #BLACK "--------" .
      say #PLAYER #POP
      say #PLAYER #POP
      set '#i 0
      set '#size #VALUE Asize
      while #i #size lt
        set '#entry #VALUE #i Aget
        set '#name '#score to #entry 0 Aget #entry 1 Aget totime
        push #i 1 + ")" . #name .. ":" .. #score ..
        say #PLAYER #POP
        inc '#i
      endwhile
      while #i #maxscores lt
        push #i 1 + ")" .
        say #PLAYER #POP
        inc '#i
      endwhile

      rem Show notification and leave if the player didn't participate in a race:

      if @starttime int 0 eq
        push #YELLOW "Go back to the start to challenge the score!" .
        say #PLAYER #POP
        return
      endif

      set '#time #CURRTIME @starttime - 
      push #YELLOW "Your time:" . #time totime ..
      say #PLAYER #POP

      rem Following part: add the current score to the highscores if necessary.

      set '#entry #PLAYER #time 2 Acreate
      set '#added false

      if #VALUE Aisempty
        set #THIS #VALUE #entry Apush
        set '#added true
      else
        set '#i 0
        set '#size #VALUE Asize
        while #i #size lt
          set '#tmp #VALUE #i Aget
          if #time #tmp Agetlast lt
            set #THIS #VALUE #i #entry Ainsert
            set '#added true
            break
          endif
          inc '#i
        endwhile
        if #VALUE Asize #maxscores lt #added not and
          set #THIS #VALUE #entry Apush
          set '#added true
        endif
      endif

      while #VALUE Asize #maxscores gt
        set #THIS #VALUE Apop
      endwhile

      if #added
        push #RED "Congratulations, new high score!" .
        say #PLAYER #POP
      endif

      rem Reset player time variable (or he could spam the scores)
      set '@starttime 0
  </event>
```

Here's how it looks like: [![Image](Highscore-Demo Image)](http://s16.postimage.org/a3t4nsaab/2012_04_06_182834.jpg)

### Advanced: Finance system with shops (UPCOMING FEATURE)
**This is a very customizable shop system where you can define shop areas with their shop NPCs, define what can be bought and what can be sold, how much the shop has on stock, how fast it regenerates if something was bought and how fast it gets rid of abundant items.**

**CURRENTLY THE NPC BOTS ARE VERY UNSTABLE (DEMONSTRATION ONLY). TRY AND USE AT YOUR OWN RISK!**

_You have to add the following events and commands into your config.xml and adapt the shop settings to your liking._

```xml
<!-- Required static additions -->
    <command name="balance" allow="1+" event="storeCreditsCmd"/>
    <command name="buy" allow="1+" event="storeBuy"/>

    <event name="onServerStart">
        run storeBotsInit
    </event>
    <event name="storeBotsInit">
        sleep 3000
        print "Initializing stores..."

        set '#i 0
        while #i $store_areas Asize lt
          set '#area $store_areas #i Aget
          set '#botname $store_areaBots #area Hget
          set '#x '#y '#z to $store_botCoords #botname Hget Aexplode

          npc #botname storeBot #x #y #z

          inc '#i
        endwhile
    </event>
    <event name="storeBotsShutdown">
        print "Shutting down stores..."

        set '#i 0
        while #i $store_areas Asize lt
          set '#area $store_areas #i Aget
          set '#botname $store_areaBots #area Hget

          npckill #botname

          inc '#i
        endwhile
    </event>

    <event name="storeEnter">
        set '#storename #POP
        push #GRAY "(wait for NPC to pickup before throwing more)" .
        push #GRAY "Sell items by throwing them on the NPC" .
        push #GRAY "Buy items with the /buy command" .
        push #BLUE "Welcome to" . #CYAN .. #storename . #BLUE . "!" .
        say #PLAYER #POP
        say #PLAYER #POP
        say #PLAYER #POP
        say #PLAYER #POP
    </event>
    <event name="storeLeave">
        push #BLUE "Thank you for your visit!" .
        say #PLAYER #POP
    </event>

    <event name="storeCreditsCmd">
        set '#arg #POP
        set '#dest #POP
        set '#val #POP

        if $store_playerBalances #PLAYER Hcontainskey not
          set '$store_playerBalances $store_playerBalances #PLAYER 0 Hput
        endif

        if #arg null eq
          push #GRAY "Your current balance is:" . #WHITE . $store_playerBalances #PLAYER Hget .. "Credits" ..
          say #PLAYER #POP
          return
        endif

        if #arg "transfer" eq not
          push GRAY "/credits transfer PLAYER VALUE" .
          push #GRAY "/credits" .
          push #GRAY "Usage:" .
          say #PLAYER #POP
          say #PLAYER #POP
          say #PLAYER #POP
          return
        endif

        if getplayers #dest Acontains not
          push #RED "Player not online!" .
          say #PLAYER #POP
          return
        endif
        
        if $store_playerBalances #dest Hcontainskey not
          set '$store_playerBalances $store_playerBalances #dest 0 Hput
        endif
        
        if #val 0 gt not
          push #RED "Invalid amount!" .
          say #PLAYER #POP
          return
        endif

        if #val $store_playerBalances #PLAYER Hget gt
          push #RED "You have not enough Credits!" .
          say #PLAYER #POP
          return
        endif
        
        set '#newsrc '#newdest to $store_playerBalances #PLAYER Hget $store_playerBalances #dest Hget
        set '#newsrc #newsrc #val -
        set '#newdest #newdest #val +
        set '$store_playerBalance $store_playerBalance #PLAYER #newsrc Hput #dest #newdest Hput

        push #GREEN #val . "Credits transferred to" .. #dest ..
        say #PLAYER #POP
        push #GREEN #val . "Credits received from" .. #PLAYER ..
        say #dest #POP
    </event>
    <event name="storeBuy">
        set '#i 0
        while #i $store_areas Asize lt
          set '#area $store_areas #i Aget
          if #PLAYER #area isinarea
            break
          endif

          set '#area null
          inc '#i
        endwhile

        if #area null eq
          push #RED "Go to a store!" .
          say #PLAYER #POP
          return
        endif

        set '#buylist $store_listBuy #area Hget
        set '#stockconf $store_stockConf #area Hget
        set '#stocklist $store_listStock #area Hget
        
        set '#timepassed #CURRTIME $store_lastVisit #area Hget -
        set '$store_lastVisit $store_lastVisit #area #CURRTIME Hput

        set '#keys #stocklist Hkeys
        set '#i 0
        while #i #keys Asize lt
          set '#key #keys #i Aget
          set '#onstock #stocklist #key Hget
          set '#max '#refill '#interval to #stockconf #key Hget Aexplode

          if #onstock #refill eq
            inc '#i
            continue
          endif

          set '#supply #timepassed #interval /
          set '#required #refill #onstock -
          if #required 0 gt
            if #supply #required gt
              set '#onstock #onstock #required +
            else
              set '#onstock #onstock #supply +
            endif
          else
            if #supply #required -1 * gt
              set '#onstock #onstock #required +
            else
              set '#onstock #onstock #supply -1 * +
            endif
          endif
          set '#stocklist #stocklist #key #onstock Hput
          
          inc '#i
        endwhile
        set '$store_listStock $store_listStock #area #stocklist Hput

        set '#item #POP
        set '#count #POP

        if #count null eq
          set '#count 1
        endif

        if #item null eq
          push #GRAY "/buy item [count]" .
          push #GRAY "/buy list" .
          push #GRAY "Usage:" .
          say #PLAYER #POP
          say #PLAYER #POP
          say #PLAYER #POP
          return
        endif


        if #item "list" eq
          set '#keys #buylist Hkeys
          
          push #GRAY "Price list:" .
          say #PLAYER #POP

          set '#i 0
          while #i #keys Asize lt
            set '#key #keys #i Aget
            set '#price #buylist #key Hget
            set '#onstock #stocklist #key Hget
            set '#max '#refill '#interval to #stockconf #key Hget Aexplode

            push #YELLOW #key getitemalias . #GRAY . "(" .. #onstock . "of" .. #max .. ")" . " : " . #WHITE . #price . "Credits" ..
            say #PLAYER #POP

            inc '#i
          endwhile
          execcmd credits
          return
        endif

        if #item int 0 eq
          set '#item #item getitemid
          if #item null eq
            push #RED "Could not find an item with this name!" .
            say #PLAYER #POP
            return
          endif
        endif

        if #keys #item Acontains not
          push #RED "This shop does not sell this item!" .
          say #PLAYER #POP
          return
        endif

        if #count #stocklist #item Hget gt
          push #RED "This shop does not have as much as you want! Come back later!" .
          say #PLAYER #POP
          return
        endif

        set '#playerbalance $store_playerBalances #PLAYER Hget
        set '#pricesum #buylist #item Hget #count *

        if #playerbalance #pricesum lt
          push #RED "You have not enough Credits!" .
          say #PLAYER #POP
          return
        endif 

        set '#stocklist #stocklist #item #stocklist #item Hget #count - Hput
        set '#playerbalance #playerbalance #pricesum -

        set '$store_playerBalances $store_playerBalances #PLAYER #playerbalance Hput
        set '$store_listStock $store_listStock #area #stocklist Hput

        execcmd give #item #count
        execcmd credits
    </event>

    <event name="storeBot">
      set '#botname #POP
      set '#trigger #POP

      if #trigger "collect" eq
        if #PLAYER null eq
          return
        endif

        set '#id #POP
        set '#cnt #POP
        set '#dat #POP

        if #dat int 0 eq not
          set '#id #id ":" . #dat .
        endif
        
        set '#i 0
        while #i $store_areas Asize lt
          set '#area $store_areas #i Aget
          if #PLAYER #area isinarea
            break
          endif

          set '#area null
          inc '#i
        endwhile

        if #area null eq
          return
        endif

        push #GRAY Got . #cnt .. of .. #id getitemalias .. "!" .
        say #PLAYER #POP

        set '#selllist $store_listSell #area Hget
        set '#stockconf $store_stockConf #area Hget        
        set '#stocklist $store_listStock #area Hget
        set '#keys #selllist Hkeys

        if #keys #id Acontains not
          push #RED "This shop does not buy this item!" .
          say #PLAYER #POP
          push #id ":" . #dat .
          execcmd give #POP #cnt
          return
        endif

        set '#max '#refill '#interval to #stockconf #id Hget Aexplode
        set '#hypo #stocklist #id Hget #cnt +
        if #cnt #stocklist #id Hget + #max gt
          push #RED "This shop can not buy so much now! Come back later!" .
          say #PLAYER #POP
          push #id ":" . #dat .
          execcmd give #POP #cnt
          return
        endif

        set '#playerbalance $store_playerBalances #PLAYER Hget
        set '#pricesum #selllist #id Hget #cnt *
        
        set '#stocklist #stocklist #id #stocklist #id Hget #cnt + Hput
        set '#playerbalance #playerbalance #pricesum +

        set '$store_playerBalances $store_playerBalances #PLAYER #playerbalance Hput
        set '$store_listStock $store_listStock #area #stocklist Hput

        execcmd credits
        return
      endif
    </event>

    <event name="store_lastVisit" />
    <event name="store_playerBalances" />

<!-- Stuff to be customized -->
    <dimension name="Earth">
        <area name="Store" start="-13,0,1" end="-7,255,-4" onenter="storeEnter" onleave="storeLeave"/>
    </dimension>

    <event name="store_areaBots" value="{Store:Salesman}"/>
    <event name="store_areas" value="[Store]"/>
    <event name="store_botCoords" value="{Salesman:[-10\,64\,-2]}"/>
    <event name="store_listBuy" value="{Store:{1\:1\,17\\:2\:1\,3\:3\,4\:4}}"/>
    <event name="store_listSell" value="{Store:{17\\:2\:1\,1\:1\,3\:3\,4\:4}}"/>
    <event name="store_listStock" value="{Store:{1\:20\,3\:50\,17\\:2\:108\,4\:89}}"/>
    <event name="store_stockConf" value="{Store:{1\:[128\\,64\\,1000]\,17\\:2\:[128\\,64\\,1000]\,3\:[128\\,64\\,1000]\,4\:[128\\,64\\,1000]}}"/>
```

#### Installation
Add the commands, areas and events to your config.xml at the appropriate places. Note that of course you can use your old ``onServerStart`` event and just add ``run storeBotsInit`` and you can define the store areas within your existing ``dimension`` tag.

This script includes a demo store. To test it, just change the Store area coordinates and the NPC bot spawn coordinate in ``store_botCoords``.

#### Usage
The new command ``credits`` allows to see your balance (by calling it without parameters) and to transfer money to other players with ``/credits transfer PLAYER AMOUNT``.

The new command ``buy`` works only inside of shops you defined and allows to show what the shop sells (``/buy list``) or buy some blocks or items with your money (``/buy ITEMNAME [amount]``).

You can sell stuff to the NPC by throwing it on the ground in front of him. Do this carefully and wait until he picks up what is there before throwing more at him, or you WILL lose items for good. Better throw whole stacks from the inventory, if you want to sell huge amounts. It is faster and safer _(a 64x stack at once will work for sure, 64x pressing Q will make you really sad)_. If the NPC does not want your stuff, you will get it back.

**Currently, the bots might not work correctly and DC all the time. If this happens, rename the bot and restart.**

#### Define new shops
This unfortunately is the quite uncomfortable part **(a shop generator tool to ease this job is already in development)**

_When doing this, do not forget the escaping backslashes within the data parts, or it won't be read correctly._

First, decide on a new shop name. Let's call our new shop ``BasicStore``.
Now, let's define the area for the shop where you want it, e.g.:

``<area name="BasicStore" start="-10,0,20" end="10,255,40" onenter="storeEnter" onleave="storeLeave"/>``

Add this shop to the list of defined stores:

``<event name="store_areas" value="[Store,BasicStore]"/>``

Choose a name for the bot (e.g. ``Carl``) and associate him with the shop in the ``store_areaBots`` event:

``<event name="store_areaBots" value="{Store:Salesman,BasicStore:Carl}"/>``

Decide the spawn location for this bot (inside the defined area!) and add it to the ``store_botCoords`` event:

``<event name="store_botCoords" value="{Salesman:[-10\,64\,-2],Carl:[0\,64\,30]}"/>``

Decide which items users will be able to buy here at what cost, do the same for selling. Here we want to buy and sell stone for 1 credit, birchtrunks for 1 credit, dirt for 3 credits and cobblestone for 4 credits. _You can make different prices for buying and selling to make players think more before exchanging their items and also buy and sell completely different things._ You have to use the [data values](http://www.minecraftwiki.net/wiki/Data_values#Block_IDs_.28Minecraft_Official_Release.29) for the definitions. Here 17:2 means it is wood (17), subtype birchtree (2).

```
<event name="store_listBuy" value="{.....,BasicStore:{1\:1\,17\\:2\:1\,3\:3\,4\:4}}"/>
<event name="store_listSell" value="{......,BasicStore:{17\\:2\:1\,1\:1\,3\:3\,4\:4}}"/>
```

Decide, how much of every item is there at the start in the same manner:
``<event name="store_listStock" value="{....,BasicStore:{1\:20\,3\:50\,17\\:2\:108\,4\:89}}"/>``

And finally, add some dynamics to this store by defining the maximum amount for each item the shop can keep, the amount to which it will refill automatically, if below and reduce if above and the interval in milliseconds after which the amount is in-/decreased by 1. In our example all those items share the same settings - maximum store of 128, refill value of 64 and change interval of 1000ms (-> 1 sec).

``<event name="store_stockConf" value="{Store:{1\:[128\\,64\\,1000]\,17\\:2\:[128\\,64\\,1000]\,3\:[128\\,64\\,1000]\,4\:[128\\,64\\,1000]}}"/>``

This makes everything more realistic and forces players to wait before selling too much useless crap to gain lots of money and also prevents them from buying too much at once.

Note that ``store_listStock`` and ``store_stockConf`` must include all item ids which are present in both buying and selling lists.

If you made it through, your shop is ready to be used! Have fun and good luck!

### Other ideas

* Use teleport events as portals instead of using warp commands to improve the atmosphere
* Show some random funny message upon a players death (_onPlayerRespawn_ event)
* Create some logic riddle and use event-buttons instead of tendious redstone circuits
* Create an awesome adventure dungeon and lock players within it (like in example above)
* **If you create something awesome with events, don't hesitate to share it with the rest of the world!**