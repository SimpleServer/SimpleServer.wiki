### Advanced: Finance system with shops
**This is a very customizable shop system where you can define shop areas with their shop NPCs, define what can be bought and what can be sold, how much the shop has on stock, how fast it regenerates if something was bought and how fast it gets rid of abundant items.**

**Currently the NPC bots are not completely stable. Try and use at your own risk!**

_You have to add the following events and commands into your config.xml and adapt the shop settings to your liking._

```xml
    <!-- Required static additions -->
    <command name="balance" allow="1+" event="storeCreditsCmd"/>
    <command name="buy" allow="1+" event="storeBuy"/>

    <event name="onServerStart">
        sleep 3000
        launch storeBotsRestartService
    </event>

    <event name="storeBotsInit">
        print "Initializing store bots..."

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
        print "Shutting down store bots..."

        set '#i 0
        while #i $store_areas Asize lt
          set '#area $store_areas #i Aget
          set '#botname $store_areaBots #area Hget

          npckill #botname

          inc '#i
        endwhile
    </event>
    <event name="storeBotsRestartService">
        run storeBotsInit

        while true
          sleep 360000
          push #GRAY "Please stop NPC transactions! Bots restarting in 5 seconds!" .
          broadcast #POP
          sleep 5000
          run storeBotsShutdown
          sleep 3000
          run storeBotsInit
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

    <event name="storeUpdateStock">
        set '#area #POP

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

        push #GRAY "Picked up" . #cnt .. "of" .. #id getitemalias .. "!" .
        say #PLAYER #POP

        push #area
        run storeUpdateStock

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
        if #hypo #max gt
          push #RED "This shop can not buy so much now! Come back later!" .
          say #PLAYER #POP
          push #id ":" . #dat .
          execcmd give #POP #cnt
          return
        endif

        set '#playerbalance $store_playerBalances #PLAYER Hget
        set '#pricesum #selllist #id Hget #cnt *
        
        set '#stocklist #stocklist #id #hypo Hput
        set '#playerbalance #playerbalance #pricesum +

        set '$store_playerBalances $store_playerBalances #PLAYER #playerbalance Hput
        set '$store_listStock $store_listStock #area #stocklist Hput

        execcmd credits
        return
      endif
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

        push #area
        run storeUpdateStock

        set '#buylist $store_listBuy #area Hget
        set '#stocklist $store_listStock #area Hget
        set '#stockconf $store_stockConf #area Hget
        set '#keys #buylist Hkeys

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
          push #GRAY "Price list:" .
          say #PLAYER #POP

          set '#i 0
          while #i #keys Asize lt
            set '#key #keys #i Aget
            set '#price #buylist #key Hget
            set '#onstock #stocklist #key Hget
            set '#max '#refill '#interval to #stockconf #key Hget Aexplode

            push #YELLOW #key getitemalias . #GRAY . "(" .. #onstock . '/ . #max . ")" . " : " . #WHITE . #price . "Credits" ..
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
          push #GRAY "/credits transfer PLAYER VALUE" .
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

**Currently, the bots might not work correctly and DC. If this happens too often, rename the bot or delete it's player.dat + reinitialize.**

#### Define new shops
**To define shops easily, we developed a seperate tool: [ShopTool](https://github.com/SimpleServer/ShopTool)**

If you want to do it manually or see the syntax, here is the description.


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
