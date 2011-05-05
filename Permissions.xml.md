## Introduction

If you are already an experienced SimpleServer user, you might wonder, where the half of your configuration files is gone and what the hell this new permissions.xml is. The simple answer is - permissions.xml IS your old configuration - in a new format (plus some extras, but that comes later).
The permissions.xml is probably the biggest change coming with SimpleServer 8.0, so you should take some time to become familiar with it.

The first striking fact is - permissions.xml is, as already the filename says, an XML file. If you have no idea what this is, you might like to [read about it](http://en.wikipedia.org/wiki/XML). If you are lazy, here a Mini-Tutorial:
What you need to know is that XML consists of elements enclosed in <> (brackets). Some of these elements might have a body in between an opening and closing tag. Example:
`<a> some text </a>`. `<a>` is the opening tag, `some text` is the body and `</a>` is the closing tag. A closing tag is always the name of the opening tag, prepended with a slash. Elements without a body can be combined into a notation like `<a />`, making a closing tag unneccessary - you see, that the slash now is before the closing bracket. The body can also contain more such elements, so that XML allows to structure data precisely in a more or less human readable way. Elements can also have attributes - fields holding some value. Example: `<person firstname="adam" lastname="smith" />`. Here the attributes are firstname and lastname.

This quick information should be enough to get you started hacking your permissions.xml, so now lets examine the different parts of permissions.xml...

# Map-wide settings

## Groups
The groups are specified within the `<groups>` Element. A group has the form:

`<group name="groupName" id="Number" color="clrStr" showTitle="true|false" ignoreChestlocks="true|false" />`

`groupName` can hold any name you want the group to have (shown if `showTitle="true"`)

The `id` must be a regular **integer number**, like 0,1,2,3,4,5...

The `color` determines the color a player's name is seen in the chat depending of his group and has to be a hexadecimal digit - so valid values are **0-9** and **a-f** for the different colors.

`showTitle` decides whether the group name is shown beside the player's name and can have one of the values **true** or **false**

`ignoreChestlocks` should only be true for admin or mod groups. These have access to **ALL** chests, disregarding their locking state. It can also have a value of either **true** or **false**.

## Members
Members are specified in the `<members>` element. A member definition tells SimpleServer which group is to be assigned to a player. There are two types of members you can define here - based on nickname or based on the IP. The two common definitions are:

`<player name="nickname" group="id" />`

`<ip address="X.X.X.X" group="id" />`

Where `group` shall be a valid id from a group you specified in the `<groups>` section, `name` shall be the **lowercase** nickname of the player and `address` shall be a well-formed IP address.

If a player fits with both IP and nickname settings, the **higher** group is used.
## Permissions
The `<permissions>` element is just a container grouping the permission-related settings based on the group and member specifications above... It can contain one `<commands>` and one `<blocks>` element.

### Commands
The `<commands>` element contains the permissions and settings for all available commands. A typical command-element is like the following one:

`<command name="command" aliases="cmd,comd" allow="permissionString" />`

`name` must be the real command name (without the ! or / prefix).

The `aliases`-attribute is optional and can be set to a list of comma seperated names, which should also refer to this command (here - `cmd` and `comd` will both invoke the `command`-command.

the `<command>` element can also have 2 optional attributes, which are set to **false** as default - you can set `hidden="true"` and `forward="true"`. If you set **hidden**, the command will not be shown, when using the **!help** command (but is still useable). If you set **forward**, the command will be forwarded to the mod you are using (e.g. Bukkit).

Now let's look in detail at the obligatory `allow` attribute. The `permissionString` is the crucial part of the element, telling SimpleServer who is allowed to use this command. Because it's very flexible, let's look at some examples:

`allow="1,3,5"` - Only the groups 1, 3 and 5 are allowed to use this command.

`allow="2,4+"` - The group 2 and all groups higher-or-equal 4 can use this command. If you have groups **1,2,3,4,5,7** - **2,4,5,7** will be able to use this command.

`allow="-"` and `allow=""` mean the same thing - no group can use the command.

But that's not all about the syntax - since SimpleServer 8.0 you can allow commands even to specific players! Again, some examples:

`allow="3+;foo,bar"` - Groups >= 3 AND the players **foo** and **bar** are allowed to use this command. That means, **it does not matter which group those players are in**.

So you see, you can specify a comma-seperated list of individual players after a semicolon following the group listing.

You can also leave out the group listing all together, but you have to type a semicolon, for example if you want a command to be usable by the admin with the name **baz** you would write: `allow=";baz"`

If you like, you can write `allow="-;baz"` instead, if that looks nicer to you, because `-` and an empty group list mean the same thing.

Now, everytime you see `permissionString` in the following parts, you know that you can insert a group and/or nickname list as described here.

### Blocks
The `<blocks>` element can have following optional attributes:

`allowPlace="permissionString"`, `allowDestroy="permissionString"` and `allowUse="permissionString"`.

If one of those is missing, SimpleServer assumes, that there are **no restrictions** concerning the action in question (block placement, digging and usage). The default global blocks setting looks loke this:

`<blocks allowPlace="1+" allowDestroy="1+" allowUse="1+">`

`<block id="7" allow="-" />`

`</blocks>`

As you see, only players in the groups >= 1 can interact with the world and noone is allowed to place TNT (id="7").

Here you also see how to make exceptions to specific block types - you add a `<block>` element into the `<blocks>` container and override the setting for **block placement**. Note that you can not override the other actions for different block types, because SimpleServer does not know what kind of block the block being digged or used is.

Now, for the single `<block>` elements you can also add the additional attribute `disallow="permissionString"`, to indicate who is explicitly **not** allowed to place such a block. Example:

`<block id="1" allow="2+" disallow="10,12;foo" />` - here all groups >= 2 **except** the groups 10 and 12 and the player `foo` can place stone (id="1"). As you see, the disallow-attribute overrides the allow-attribute. You can use a combination of both attributes to achive quite complex permission settings, which might be especially useful, if you want to create areas...

# Areas