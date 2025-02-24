As the title suggests, this system allows players to trade items with one another.

**The Process:**
1. The trader runs /trade \<player> and the receiving player clicks on the trade request message they receive to start the trade.
1. The trade GUI opens for both players and the players can place their items in their respective slots.
1. When the items are placed, each player clicks on their respective accept button.
1. Once both players accept the trade, a short countdown occurs and then the trade is executed.

**Configuration:**
General trade configuration (such as the trade prompt, trade request duration, countdown duration, etc) is located inside **settings.yml** within the **Trading** section.

The trading menu can be configured within the **Trading_Menu** section inside **menus.yml**.

Other trading message customization is located in your messages file inside the **localization** folder.

>[!NOTE]
> Players can disable trade requests inside their preferences using the **/ecopreferences** command.