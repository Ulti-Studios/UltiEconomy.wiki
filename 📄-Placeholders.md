>[!NOTE]
> For Message File & menus.yml Placeholders, not all placeholders are documented as some are self-explanatory.

**PlaceholderAPI:**
- **%ultieconomy_pull_from_bank%** - Displays whether the player has enabled to pull withdraws from a bank if they don't have enough in their wallet.
- **%ultieconomy_accepting_trades%** - Displays whether the player is accepting trades.
- **%ultieconomy_accepting_payments%** - Returns whether the player is accepting payments.
- **%ultieconomy_notify_wallet_transactions%** - Shows if the player will get notified for wallet transactions.
- **%ultieconomy_bank_to_pull_from%** - Returns the bank account to pull from if pull from bank is enabled.
- **%ultieconomy_wallet_balance_{currency_name}%** - Shows the player's wallet balance for the specified currency. If no currency is specified, then we default to the set Vault currency.
- **%ultieconomy_total_balance_{currency_name}%** - Shows the player's total balance for the specified currency (wallet + all bank accounts they own). If no currency is specified, then we default to the set Vault currency.
- **%ultieconomy_currency_displayname_{currency_name}%** - Shows the display name of the currency specified. If no currency is specified, then we default to the set Vault currency.

**Message File:**
- **{currency_display}** - The displayname of the currency.
- **{currency_name}** - The name of the currency, uncolored.
- **{toggled}** - Shows if the feature is toggled on or off.
- **{player_display}** - The displayname of a player.
- **{player_name}** - The name of a player, uncolored.
- **{transaction_display}** - The display amount of a bank transaction.
- **{booster_display}** - Display name of a booster.
- **{booster_name}** - Name of the booster, uncolored.

>[!NOTE]
> For the menus.yml file, see the top of its file.