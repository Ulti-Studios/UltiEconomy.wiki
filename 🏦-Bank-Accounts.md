Currencies can be stored in a player's wallet, but if players are looking for more secure ways to store their earnings, they can open a bank account for the currencies that allow bank accounts. Besides the basics shown in this page, you can learn more about our bank account system in the subpages of this section.

>[!NOTE]
> In addition, if configured, players opening a bank account must pay a fee of the selected currency to open the account. This fee isn't actually taken from the player, but rather is used as a starting balance for the account. This can be set or disabled in the settings.yml's Bank section under the Opening_Fee setting.

## How to Open a Bank Account? (Command Approach)
1. Use the /banks open command
1. Follow the prompts as instructed.

>[!NOTE]
> In addition, if you have the ultieconomy.banks.open.others permission, you can open bank accounts for other players using the /banks open command.

## How to Open a Bank Account? (GUI Approach)
1. Use the /banks command.
1. Click on the open bank account button.
1. Follow the prompts as instructed.

## How to Leave/Remove a Bank Account? (Command Approach)
Use the **/banks delete** command, specifying the bank ID, whether to move funds to another storage (true/false), and the bank ID to move funds to or "wallet" if you wish to move funds. If you wish to remove a bank account you don't own, use the **/banks leave** command to leave that bank account.

>[!NOTE]
> In addition, if you have the ultieconomy.banks.delete.others permission, you can remove bank accounts for other players using the /banks delete command.

## How to Leave/Remove an account? (GUI Approach):
1. Use the /banks command.
1. Right-click on the bank account you wish to leave/remove.
1. Confirm that you want to leave/remove the account.

## Bank Settings:
There are various settings to configure bank accounts. Most of these settings are per account, but there are some settings that can be applied globally. To access the bank account settings, run /banks and select the bank account you want to configure.

![ueconomy-bank-menu.png](https://github.com/user-attachments/assets/ebfeb0dd-159e-460f-a2ec-b477cfe18308)

### Bank Account Settings:
- **Name**: Self-explanatory, but the name can always be changed.
- **Type**: Allows you to configure the type of bank account. This allows for further customization such as say only applying interest for saving accounts or only do overdrafts for checking accounts.
- **Icon**: This item is how the bank account is displayed in menus.
- **Members**: Opens the members management menu.
- **Balance**: See and manage your bank account's balance in another GUI.
- **Roles**: See and manage the roles of this bank account in another GUI.
- **Transaction History**: See your bank account transactions in another GUI.
- **Overdraft Protection**: This enables/disables and configures the overdraft protection for your bank. For more info, see the Bank Overdrafts page.
- **Freeze Account**: This freezes your balance and disallows any deposits and withdraws from being made.
- **Transfer Ownership**: Allows you to transfer the ownership of the account to someone else.

### Global Bank Settings:
In addition to these, you can also configure things like the opening fee (or balance) required for bank accounts, whether the accounts should be zeroed before they can be deleted, and whether bank accounts have interest or overdrafts. 

All of these can be configured within the **settings.yml** file. You can also create Predefined Bank Roles that players can import into their bank accounts to save them time. More details about that are located in the Bank Roles section.

## Bank Overdrafts
When your bank account can't cover a balance owed, an overdraft is created. Once you reach a certain number of overdrafts, the account gets deleted. 

However, you can customize the types of bank account this applies for, the limit before deletion, and in addition, whether we should forgive overdrafts after a certain amount of time. In other words, after a certain amount of time of an overdraft being given, the overdraft would be removed and would no longer be counted against the account holder.

All of these settings are configurable in the **settings.yml** under the **Overdrafts** section within the Banks section.

### Overdraft Protection:
To help prevent overdrafts, bank accounts have the option to set up a backup method to pull funds from if an entire balance can't be paid. This can be another bank account or the account holder's wallet. This is configured per account in the account's settings via **/banks**.

## Bank Roles
Bank Roles allow you to manage how other members can manage your account. Whether it's depositing, withdrawing, changing settings, etc. 

Each bank account starts with a default role that all members will join when they are added to the account. Permissions set here will be applied to all members of the account. However, you can create custom roles to go along with the default role (such as Admin, Editor, etc). What roles are created are per account and are endless.

>[!NOTE]
> Bank Account Owners have all permissions, regardless of what role they have, and can manage people of all roles.
>
>In addition, if the person creating a role or managing the role isn't the account holder, they must have the Manage Roles or Administrator permission for the bank account they are creating roles for. See the Permissions section for more details about these permissions.

### How to create roles?:
<details>
  <summary><b>GUI Approach</b></summary>
1. Use the /banks command, click the account you want to create a role for, and click on the Roles button.<br>
2. Click on the new role button.<br>
3. Follow the prompt as instructed.<br>

Players can also import pre-defined roles to save themselves some time. See the Pre-defined Roles section for more info.
</details>

**Command Approach:** Use the /bankroles {bank id} new {role} command.

### Configuring Roles:
Once you have the role created, you can either configure it via a GUI or via the subcommands offered through the **/bankroles** subcommands.

**Way #1:**
1. To get started, you can either go to the roles GUI you were in to create the role OR you can use **/bankroles {bank id} view {role}** to access the GUI.
1. From there, you can configure the role's name, display name, priority, members of the role, etc.

**Way #2:**
- Use the **/bankroles {bank id} set {role}** command to configure the main role settings. Full usage will depend on what you are specifically configuring.
- To add members, use the **/bankroles {bank id} addmember {role} {user}** command. 
- For removing members, use the **/bankroles {bank id} removemember {role} {user}** command.

### Removing Roles:
If you no longer want a role to be on an account, then you can do so by either right-clicking on the role inside the roles GUI OR use the **/bankroles {bank id} remove {role}** command.

### Pre-defined Roles:
As an admin, you're able to create a pre-defined role for players to import into their bank account's roles.

1. To get started, use the **/ueconomy predefinedrole add {role}** to create the role.
1. You can then open the configuration for the role using the **/ueconomy predefinedrole edit {role}** command.
1. From there, you can configure the role to your likings.

You can also delete these roles using the **/ueconomy predefinedrole remove {role}** command.

### Permissions:
This section is a quick reference to all the permissions you can give bank roles.

- **Administrator**: Grants every permission (except deleting the account). This is a dangerous permission and should only be given to those you trust.
- **Add Members and Remove Members**: Self-explanatory.
- **Manage Roles**: Users will be able to manage roles and user's roles below their highest role.
- **View Transaction History**: Ability to see the transaction history of this bank account.
- **Deposit, Withdraw, Change Name, Change Type, Change Icon, Freeze Account, and Manage Overdraft Protection**: Self-explanatory.

## Commands:
**/ueconomy Bank Commands:**
- **/ueconomy predefinedrole {args}** - Allows you to either create, remove, list, or edit pre-defined roles. Full command usage will depend on the action you wish to do.
- **/ueconomy purgeoverdrafts** - Purge any expiring overdrafts.

**Regular Bank Commands:**
- **/bankroles {bank id} {action} {role}** - Allows for management of bank roles for a bank account. Full command usage will depend on the action you wish to do.
- **/banks [view|togglefreeze|open|delete|edit|findall]** - Allows to either open the bank account GUI or to do other various actions. Full command usage will depend on the action you wish to do.
- **/deposit {bank} {amount} [note]** - Deposits a specified amount to a specified bank account.
- **/withdraw {bank} {amount} [note]** - Withdraws a specified amount from a specified bank account.