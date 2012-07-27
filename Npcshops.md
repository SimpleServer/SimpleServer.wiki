### Advanced: Finance system with shops
**This is a very customizable shop system where you can define shop areas with their shop NPCs, define what can be bought and what can be sold, how much the shop has on stock, how fast it regenerates if something was bought and how fast it gets rid of abundant items.**

**Currently the NPC bots are not completely stable. Try and use at your own risk!**

#### Installation
Doing something like this without tool support is not really pretty. So use ShopTool instead -> see [here](https://github.com/SimpleServer/ShopTool).

#### Usage
The new command ``balance`` allows to see your balance (by calling it without parameters) and to transfer money to other players with ``/balance transfer PLAYER AMOUNT``.

The new command ``buy`` works only inside of shops you defined and allows to show what the shop sells (``/buy list``) or buy some blocks or items with your money (``/buy ITEMNAME [amount]``).

You can sell stuff to the NPC by throwing it on the ground in front of him. Do this carefully and wait until he picks up what is there before throwing more at him, or you WILL lose items for good. Better throw whole stacks from the inventory, if you want to sell huge amounts. It is faster and safer _(a 64x stack at once will work for sure, 64x pressing Q will make you really sad)_. If the NPC does not want your stuff, you will get it back.