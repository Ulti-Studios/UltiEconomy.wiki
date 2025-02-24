This page shows all the permissions we have in UltiEconomy. We recommend using LuckPerms as a permission plugin as its the best free permissions plugin on the market with so much to offer.

You can see the required permission directly within the error message that requires a permission.

## Important:
**If you're an operator or have the * permission, and would not like something applied to you,** simply give yourself that as a negative permission. For instance, to stop yourself from receiving interest in your bank accounts, give yourself "-ultieconomy.bank.receiveinterest" permission. *If you have LuckPerms, this would be "ultieconomy.bank.receiveinterest" permission with a value of false.*

## TIP: Tax & Fee Permissions
Tax and fee permissions are dependent on the currency, the rate of said tax/fee, and the tax/fee itself. The syntax is as follows:
- **Tax Permission: ultieconomy.tax.{currency}.{rate}.{percent}** (e.g. ultieconomy.tax.block_bucks.deposit.15 sets to withhold 15% of block buck bank deposits from the user).
- **Fee Permission: ultieconomy.fee.{currency}.{rate}.{amount}** (eg. ultieconomy.fee.block_bucks.adding_members.300 sets the fee to add members to bank accounts for the user to 300 block bucks).

>[!NOTE]
> To have users bypass these systems, you can give them the **ultieconomy.bypass.tax.{rate}** for tax bypassing and/or **ultieconomy.bypass.fee.{rate}** for fee bypassing. Replace the {rate} placeholder with the name of the tax or fee. See below for available options.

These values are available for the {rate} placeholder:

**Taxes:**
- deposit
- withdraw
- pay

**Fees:**
- rename_bank_account
- change_bank_icon
- adding_members
- change_bank_type
- transfer_bank_ownership

## Permissions List
To see all permissions offered, type **/ueconomy perms**. Through this method, it's easier to maintain what permissions are offered and you can see what permissions you have when you run this command in-game.

![ultieconomy-perms](https://github.com/user-attachments/assets/3244f7f9-f867-4893-a7af-b09dadd60171)