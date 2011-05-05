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

### Commands

### Blocks

# Areas