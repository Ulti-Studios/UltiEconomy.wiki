Admins can set create as many currencies as they wish. However, one of the created currencies must be set as the Vault currency. This is the currency that Vault will use outside of this plugin. Below is how to create and delete currencies, but also take a look at the subpages to learn more about our currency system and how to further customize these currencies.

## How to Create Currencies? (Command Approach):
1. Use the /ueconomy currency create command, giving the name you'd like to call the currency.
1. The currency is then created if it doesn't already exist.

You can also create currencies via a GUI if you prefer.

## How to Create Currencies? (GUI Approach):
1. Use the /ueconomy currency menu command.
1. Click on the new currency button.
1. Enter the name you'd like to call the currency.

## How to Delete Currencies?:
Currencies can deleted by either using the **/ueconomy currency remove** command **OR** by right clicking the currency you want to delete in the currency selection inside the **/ueconomy currency menu** GUI.

>[!NOTE]
> You can see your listed currencies inside the mentioned GUI or via the /ueconomy currency list command.

## Currency Settings
There are various settings to configure currencies. To get started, open the Currency GUI (/ueconomy currency menu) and select the currency you want to edit. You should see a menu something like this:
![ueconomy-currency-menu.png](https://github.com/user-attachments/assets/10245574-b4ce-48cf-8885-894a5782eaa7)

Within this menu, you can configure the various settings we have to offer. You can also configure most of these by the **/ueconomy currency set** command (except for npc podiums). For NPC Podiums, see the NPC Podiums section.

### Setting Options:
- **Symbol**: This the one character that will represent the currency (such as $).
- **Simple Format**: Simple Format simplifies currency amounts at least 1,000. For example, 1,000 would be formatted to 1k and 10,500,000 would be formatted to 10.5M.
- **Display Symbol By Amount**: Should we display the currency symbol by the currency amount?
- **Allow In Conversions**: Should this currency be allowed in conversions?
- **Allow In Payments**: Should we allow player payments with this currency?
- **Allow In Banks**: Should we allow player payments with this currency?
- **Display Name**: The name of the currency to display in-game.
- **Vault Currency**: If enabled, this is the currency that integrates with Vault.
- **Display Item**: This is how the currency will be displayed in GUIs.
- **NPC Podium Settings**: Opens the NPC Podium Settings for the currency's NPC Podiums. See the NPC Podiums page for more info.

## NPC Podiums:
NPC Podiums are one easy way to display the top currency balances of your players. The balance that's used is the player's total balance (both bank accounts plus their wallet). You can configure things such as the times to set NPCs, the frequency to set them, days to set them, etc.

>[!WARNING]
> This system requires either <a href="https://ci.citizensnpcs.co/job/Citizens2/" target="_blank">Citizens</a> or <a href="https://github.com/FancyMcPlugins/FancyNpcs" target="_blank">FancyNpcs</a> to work. If you have a different NPC plugin that you wish to be supported, feel free to make a suggestion on our Discord.

### How to Create/Remove NPC Podiums?:
1. Go to the location where you want to spawn the NPC or remove the podium.
1. From where you're standing in-game, use the /ueconomy npcpodium togglepodium command, supplying the currency for the podium and the position of the podium.
	1. Example: If you wanted to make a podium for the highest balance for block bucks, you'd type, for instance, /ueconomy npcpodium togglepodium block_bucks 1.

### Configuring NPC Podiums:
Open the currency menu (/ueconomy currency menu) and go to the currency's NPC Podium settings.

Settings:
- **Enabled**: Self-explanatory.
- **Times**: The times to set NPCs (**REQUIRED TO BE SET**)
- **Frequency**: How often should we set podiums for this currency? Available Values: DAILY, WEEKLY, MONTHLY (REQUIRED TO BE SET)
- **Days of Month**: What days of the month should we set podiums? Only applies to the MONTHLY frequency.
- **Day of Week**: What day of the week should we set podiums? Only applies to the WEEKLY frequency.

### Setting NPCs:
With the podiums now configured, you're ready to have NPCs set for the podiums. You can have them automatically set with the configuration you made OR you can also force NPCs to be set with the **/ueconomy npcpodium setnpcs** command, supplying the currency to set NPCs for.

## Tax & Fees:
Certain actions can be taxed/charged for a fee such as paying, depositing/withdrawing into bank accounts, changing the bank account owner, etc. Global rates can be configured within the settings.yml file in the **Tax_And_Fees** section. However, you can give specific rates by permission node to override the global rates. These permissions are specified within the documentation of the section inside the file.

## Currency Commands:
This page is a reference to all the plugin commands related to currencies. This is handy in case you need a quick place to access all the relevant commands.

**Currency Commands:**
- **/ueconomy currency {args}** - Allows you to either create, remove, list, set currency settings, or access the currency menu. Full command usage will depend on the action you wish to do.
- **/ueconomy give {player} {amount} {currency} [note]** - Gives the specified player a specific amount of currency with the ability to add an optional note to the transaction (this is handy in case, for example, you want to award currency to bug reporters).
- **/ueconomy npcpodium {args}** - Manage NPC Podiums themselves with this command. Full command usage will depend on the action you wish to do.
- **/ueconomy take {player} {amount} {currency} [note]** - Similar to the give command above, except this takes away currency from the player rather than gives currency.

**Regular Currency Commands:**
- **/balance {currency} [user]** - Shows the balances of the specified currency for yourself or other players.
- **/baltop {mode} {currency}** - Shows the leaderboard of balances from the specified currency (global means it'll pull from the MySQL database and local means it'll pull from the player data files).
- **/convert {amount} {from} {to} [note]** - Converts a specified amount from one currency to another.
- **/ecopreferences** - Opens your economy preferences inside a GUI.
- **/pay <player> {amount} {currency} [note]** - Pays the specified player a specific amount in a specific currency.
- **/wallethistory [user] [withintimeframe]** - Shows the wallet history of yourself or another player along with the option to search within a specific timeframe (e.g. 1 week, 3 months, etc).