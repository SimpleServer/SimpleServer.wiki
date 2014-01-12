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
* **type** = valid values are "plate" and "button". As plate the event is triggered by running onto it, as button by right-clicking the block on that coordinate. 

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

### execcmd
```
execcmd command with arguments
execcmd gamemode 0
execcmd give wood 53
```

Executes a command as if the player would have entered it himself, but ignores any permissions. So you can for example make 2 events which put players into creative/survival mode, disregarding their group or give some items.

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

say #PLAYER "Hello" #name .. "!" .
execcmd gps
</event>
```

So if a player issues ``/test`` or ``/test2`` without arguments, he will be greeted and shown his coordinates. If the player issues e.g. ``/test foobar``, foobar is the top element of the stack (they are popped in the order they are passed, for convenience), so _foobar_ is written instead of the player name. **So this is more or less a generic "command line interface" to call arbitrary events, which in turn can be used to automate some other player commands.**

### Area hooks
If you have some action you want to be executed which can not be bound to a single point, rather than making lots of events, create an area as usual and then bind the event code to be executed to the ``event`` attribute. The event will be called with the action and the area name; the action will be the string "enter" and "leave" when the player enters and exits an area, respectively.

For example: you want to designate an area where players are switched into creative mode and back to survival when they leave it, without forcing them to enter commands:

```xml
<dimension name="Earth">
   <area name="A" start="0,0,0" end="32,127,32" event="creativeSwitch" />
</dimension>

<event name="creativeSwitch">
    set '#action '#area to #POP Aexplode

    if #action "enter" eq
      say #PLAYER "Entering creative area:" #area ..
      execcmd gamemode #PLAYER 1
    else
      say #PLAYER "Leaving creative area:" #area ..
      execcmd gamemode #PLAYER 0
    endif
</event>
```

The first line evaluates the array of arguments on the stack and stores them in the variables #action and #area. The rest should be self-explainatory.

### Variables
Global, permanent variables are stored within the value-attribute of an event. Other than this, there are also event-scope (local) variables, online-player-scope variables (current player who triggered the event) and the thread-scope data stack. All of these are not permanent and only exist in the specific context. **The prefixes for the variable scopes are $ for global variables (events), @ for player variables and # for local variables**. The thread stack is used for passing arguments to calls of subroutines or as a general purpose stack and is only accessed passively by using the push command, calling subroutines or by the special #POP variable. You can use variables without declaration. Reading unset variables returns "null", Setting a variable also creates it. An exception are global variables, which are bound to events in the xml file and are **not** generated automatically.

What is also important to know is that **variables are weakly typed** and are all stored in string representation. There are facilities to use them as booleans or integer numbers and if an invalid value is passed, it will be replaced by a zero value of the correct data type. The benefit is that one can hack together scripts very fast, the drawback is that one has to be **very careful** when stuff is getting more complicated.

There are some **special local variables** which are bound to some special and enviroment values and can not be overwritten:

* **#PLAYER**: The name of the player who triggered the event / player name passed to a subroutine.
* **#EVENT**: The name of the current event executed.
* **#THIS**: Same as above, but with $ prefix (to use with set)
* **#VALUE**: The value stored in the current event.
* **#COORD**: The coordinate of the current event (or null if not present)
* **#POP**: The top element on the thread data stack (consuming, null if empty)
* **#TOP**: The top element on the thread data stack (non-consuming, null if empty)
* **Color codes (like #RED,#GREEN,#BLUE)**: Evaluate to the corresponding color code

### The language
The whole thing is designed to be small, dynamic and useful, not safe or maintainable. If you don't take care, you **can** bring the whole server down, even though there are taken some measures to prevent it. So it is important to understand the language first.

Everything is just a string, with some strings at some places having special meanings. Double quotes make the parser leave the whitespace, a single quote (') before a variable makes the parser ignore a variable name to prevent the replacement with a corresponding value or a single quote before a stack operator escapes it to allow usage as a string. A prefix ($, @ or #) makes a string a variable, at the beginning of the line a string is seen as a command and within expressions some strings are seen as operators. The expression evaluation is in postfix notation and evaluates on a simple stack. All tokens left are seen as string literals, unless the semantic of some operator makes an implicit conversion.

_The language is mainly just a stack-based language with shellscript-like variable evaluation, PHP-like typing, assembler-like function calling and with custom variable scoping and possible world interactions. It may be the worst language ever created, but it works ;)_

## Calls to subroutines

Subroutines (other events) are called with the ``run`` command. All arguments passed to run are put into an array which is put onto the stack. The subroutine takes the array from the stack and can retrieve the arguments from the array. The best way to do this is to use multiple assignment in combination with array expansion (``Aexplode``). Make yourself comfortable with multiple assignment to use event arguments effectively.

The subroutine can call ``return`` to return values (events return an array so you can return multiple values). If a subroutine does not use return, an empty array is returned anyway to be consistent.

```xml
<event name="onServerStart">
  run sum 4 9
  print #POP
  run void
  print #POP
</event>
<event name="sum">
  set '#a '#b to #POP Aexplode
  return #a #b +
</event>
<event name="void">
  print #POP
</event>
```

In this example 4 and 9 are passed to ``sum``. ``sum`` gets ``[4,9]`` from the stack, expands the values and saves them to variables so ``#a`` becomes 4 and ``#b`` becomes 9. Then ``sum`` returns the sum of these values. Back in the calling function the return array is printed out, which will be ``[13]``. You can operate on the return array in the way you like. To get the 13 out, you can use Apop, Aget or Aexplode.

The event called void does not return anything explicit, but the calling function will still receive ``[]`` as the response, which will be printed out. Be aware of this when using the thread stack for some operations.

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
**Form:** ``return`` | ``return "foo" "bar"``

**Effect:** ``[]`` | ``["foo","bar"]``

Works exactly like return in a java function and leaves an event. If no expression given, returns an empty array. Otherwise the evaluated expression (which can be also multiple values).

#### run
**Form:** ``run strval postfixexp``

**Example:** ``run mySubroutine`` | ``run warpHimAway playername``

Runs the script of the given event (WITHOUT prefix!) as a subroutine of current event in the same thread. Everything following the event name will be evaluated as a postfix expression and packed into the argument array for that event. In this case the playername is passed.

#### launch
**Form:** ``launch strval postfixexp``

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
**Form:** ``broadcast postfixexp``

**Example:** ``broadcast "Now its time for our XYZ!"``

The expression is evaluated to a string which will be shown to all players as a server message.
 
#### say
**Form:** ``say strval postfixexp``

**Example:** ``say #PLAYER "Hello," #RED . #PLAYER ..``

**Effect:** the player sees the message written in red.

The first string is used as a player name, the rest is evaluated to a string and used as the message. Shows the message to the specified player.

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

#### npc
**Form:** ``npc strval strval intval intval intval``

**Example:** ``npc Salesman saleScript 10,64,20``

Spawn an NPC bot. The first argument ist the bot's player name (in the game it has the prefix npc, so ``Salesman`` becomes ``npcSalesman``), the second argument is the callback event function (more about npc callbacks <a href="#npcs">here</a>), the last arguments are the coordinates to spawn the bot on. The bot spawns in creative mode as default.

#### npckill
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

#### log
**Form:** ``log strval``

**Example:** ``log "Let's make a note of this."``

**Effect:** Prints the text to the events log file: ``2013-05-29 23:54:48	SomeEvent @L1	Let's make a note of this.``

Prints a string value to a log file rather than the console. Useful for keeping track of event usage (say, recording every time someone walks on a pressure plate).

#### logprint
**Form:** ``logprint strval``

**Example:** ``logprint "Let's make a note of this."``

**Effect:** Prints the text to the events log file: ``2013-05-29 23:54:48	SomeEvent @L1	Let's make a note of this.`` and also prints to the console: ``L1@SomeEvent msg: Let's make a note of this.``

Prints a string value to a log file, and prints to the console at the same time.

## Postfix expression operators
The scripting language uses postfix expressions for two reasons:

* easy to implement
* no ambiguity (no precedence or parantheses necessary)

So instead of writing ``(3+4)*2`` you write ``3 4 + 2 *``. At first it may seem strange, but it's quite fast to get accustomed to it. Note, that the ' escape symbol will be unescaped in expressions. If you want to escape some literal which happens to be an operator, you have to escape it (``"and"`` will be treated as an operator and won't work as string, but ``'and`` will).

Here is a list of operators which are understood. Some of them work more like things you could also have implemented as a command, but are integrated as stack operators to be more combinable. The following list shows most of them, but the only complete reference is the SimpleServer source...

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
  <tr><td>Acontains</td><td>2</td><td>Returns whether that value is stored in array or not.</td><td>[a,b,c] b Acontains -> true | [a,b,c] d Acontains -> false</td></tr>
  <tr><td>Aexplode</td><td>1</td><td>Inversion of Acreate - pushes all the elements onto the stack (useful for multiple assignment)</td><td>[a,b,c] Aexplode -> a b c</td></tr>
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
  <tr><td>getplayers</td><td>0</td><td>Array of current players on server.</td><td>getplayers -> [foo,bar]</td></tr>
  <tr><td>isinarea</td><td>2</td><td>Returns whether a specified player is located within a specified area.</td><td>foo shop isinarea -> true</td></tr>
  <tr><td>getcoord</td><td>1</td><td>Get coordinates of the player in an array.</td><td>herobrine getcoord -> [10,64,20]</td></tr>
  <tr><td>currtime</td><td>0</td><td>Returns the current time (_System.currentTimeMillis()_)</td><td>currtime -> 3472344234324</td></tr>
<!--
  <tr><td><strong>UPCOMING FEATURES</strong></td></tr>
  <tr><td>name</td><td>amount</td><td>Description</td><td>Example</td></tr>
-->

</table>

<a name="npcs" />
## NPC bots
A new feature of the event system are the NPC bots. **These are quite experimental at this stage, so it might not work as expected and is more or less limited.**

The idea is to enable the creation of more or less generic, permanent, event-programmable (currently immobile) NPCs in the game. The main reason of this was the possibility to (**finally!**) make a finance system possible without using mods!

The invocation and destruction syntax for a bot is shown in the commands section. What you need for a bot to work is also some program logic, i.e. the callback event. This event is called, if something happens to the bot. The passed parameters are:

* **the bot name**
* **the trigger**
* (optional) **trigger-specific parameters**

The name is given so that you can use the same event for different bots of the same type and you can know who's who. Also the #PLAYER variable is set to the player standing nearest to the bot. The triggers are:

### login
Triggered at the bots creation.

### respawn
Triggered as the bot respawns after death.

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
      set '#name '#trigger '#rest to #POP Aexplode
      say #PLAYER "Bot name:" #name .. "Trigger:" .. #trigger ..
      say #PLAYER "Additional parameters:"
      say #PLAYER #rest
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
          run adv_wp2check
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
        say #PLAYER #GREEN "Current Highscore: " . #VALUE int . ms ..

        if @starttime int 0 eq
          say #PLAYER "Go back to the start to challenge the score!"
          return
        endif

        set '#time currtime @starttime - 
        say #PLAYER #YELLOW "Your time:" . #time .. ms ..

        if #VALUE int 0 eq #VALUE int #time gt or
          set #THIS #time
          say #PLAYER #RED "Congratulations, new high score!" .
        endif

        set '@starttime 0
    </event>
    <event name="racereset" coordinate="461,73,300" isbutton="true">
        set '$raceend 0
        say #PLAYER "Score reset!"
    </event>
    <event name="racestart" coordinate="448,72,290" interval="1">
        set '@starttime currtime
        say #PLAYER "READY, SET, GO!!!"
    </event>
```

Here an improved version, maintaining a variable size list of the top N players and their times.. just replace ``raceend`` with:

```xml
    <event name="raceend" coordinate="461,73,300" interval="2">
      rem Size of the highscore table! Modify to your liking:
      set '#maxscores 5

      rem Pretty-print the current highscore table:

      say #PLAYER #BLACK "--------" .
      say #PLAYER #GREEN "Highscores:" .

      set '#i 0
      set '#size #VALUE Asize
      while #i #size lt
        set '#entry #VALUE #i Aget
        set '#name '#score to #entry 0 Aget #entry 1 Aget totime
        say #PLAYER #i 1 + ")" . #name .. ":" .. #score ..
        inc '#i
      endwhile
      while #i #maxscores lt
        say #PLAYER #i 1 + ")" .
        inc '#i
      endwhile

      rem Show notification and leave if the player didn't participate in a race:

      if @starttime int 0 eq
        say #PLAYER #YELLOW "Go back to the start to challenge the score!" .
        return
      endif

      set '#time #CURRTIME @starttime - 
      say #PLAYER #YELLOW "Your time:" . #time totime ..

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

#### Advanced: Finance + NPC Shop System
A glimpse on how it "looks" like: [![Image](Highscore-Demo Image)](http://postimage.org/image/7ocmto5j9/full/)

Interested? [read on here](NpcShops)

### Other ideas

* Use teleport events as portals instead of using warp commands to improve the atmosphere
* Show some random funny message upon a players death (_onPlayerRespawn_ event)
* Create some logic riddle and use event-buttons instead of tendious redstone circuits
* Create an awesome adventure dungeon and lock players within it (like in example above)
* **If you create something awesome with events, don't hesitate to share it with the rest of the world!**

##  User-Created Events

This section is for event scripts that users themselves have created for their servers.
Format your text code as follows.

*#### Your Code, by Author*

_Short description about your code._

```xml
'''xml
<event name="YourCodeHere">
say #PLAYER "Sample code"
</event>
'''
```


NOTE: Replace the apostrophes with the grave character, which looks like this: **`** This tells GitHub that it's a block of code.


#### Command redirection, by ginbot86

This event takes a command not normally supported by SimpleServer, such as **/sethome**, and redirects into **/home set**, and notifiying the player that it was automatically redirected.

```xml
<command name="sethome" event="sethome" allow="1+"/>

<event name="sethome">
say #PLAYER "Redirecting command to /home set."
execcmd #PLAYER home set
</event>
```


#### LastOn, by Xyvius

This event provides a quick output of the last few (# is configurable, default is 4) players on. As of V2.0 it also tracks the Most players that have been on at once, broadcasting whenever a new record is set.

The event should be called from the onPlayerConnect event. See the example below. (I preceed it with a sleep in order to delay the initial output till after the other "On Connect" items (i.e. MOTD, etc.)

```xml
<event name="onPlayerConnect">
    sleep 1000
    run lastOn true
</event>
```
Note:  The event is called from the onPlayerConnect event using the argument "true".  This is to be set anytime that you want the event to actually update the player name list.  The reason for this, if it is not obvious, is so that if you desire you can also set up a custom command which allows your players to view this data at will without "reordering" the list every time they do so. (See example below)

```xml
<command name="laston" allow="1+" event="lastOn"/>
```

To customize the number of Player names displayed (I use 7 on my server) simply change #numDisp from 4 to whatever you would like and adjust the number of global variables at the bottom to match (The naming scheme should be obvious).

```xml
<event name="lastOn">
rem Init Vars
	set '#update '#rest to #POP Aexplode
	set '#numDisp 4
	set '#count #numDisp
	set '#msg " "
	set '#players getplayers
	set '#numOn #players Asize
		
rem Disp Header
	say #PLAYER "§6-=== Last" #numDisp .. "Players to LogOn / ReSpawn ===- §1(lastOn v2.0 By:Xyvius)§r" ..
		
rem Disp last players on
	while #count 0 gt
		set '#msgA "§6" #count . ":§f" .
		set '#msgB "'$lastOn_" #count . evalvar
		if #msgB "Xyvius" eq
			set '#msgA "§b" #count . ":§9" .
		endif			
		set '#msg #msg #msgA .. #msgB ..
		dec '#count
	endwhile
	say #PLAYER #msg

rem Set $lastOn_X (Max On Simu.)
	if #numOn $lastOn_X gt
		set '$lastOn_X #numOn
		broadcast "§6New Record! - Most Players Online: §e" $lastOn_X .. " §6Players§r" ..
	else
		say #PLAYER "§6-=== Most players Online: §e" $lastOn_X .. " §6Players§r" ..
	endif
	
rem Update List?
	if #update true eq
	rem Check player in list?
		set '#limit #numDisp
		while #count #numDisp lt
			inc '#count
			set '#player "'$lastOn_" #count . evalvar
			if #PLAYER #player eq
				set '#limit #count
			endif
		endwhile
	rem Set Shift Limit
		if #limit #count lt
			set '#count #limit
		endif
	rem Shift names
		while #count 1 gt
			set '$lastOn_ #count . '$lastOn_ #count 1 - . evalvar
			dec '#count
		endwhile
	rem Set player to last on
		set '$lastOn_1 #PLAYER
	endif

</event>
<event name="lastOn_1" value="---"/>
<event name="lastOn_2" value="---"/>
<event name="lastOn_3" value="---"/>
<event name="lastOn_4" value="---"/>
<event name="lastOn_X" value="0"/>
```
