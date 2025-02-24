Need to travel back in history with your transactions? Perhaps to look up, for example, a deposit you placed in a week ago? Transaction Histories make this possible.

Wallets and bank accounts store transactions made, whether it was depositing, withdrawing, paying someone, or converting currencies.

You can configure whether this system functions, what types of transactions to store (deposit, withdraw, etc), and whether we purge stored transactions after a specified amount of time. These settings can be found in the settings.yml file inside the **Transaction_History** section.

## Finding Transaction Histories:
Each player that has transactions stored will be placed in their own yml file inside the **transactions** folder. You can also find transactions in-game, depending on whether they are bank or wallet transactions.

## Wallet Transactions:
The **/wallethistory** command allows you to find wallet transactions. However, the full usage depends on how you wish to lookup these transactions.

- **If you're finding your own transactions and aren't looking them up within a specific duration:**
  - Use the /wallethistory command by itself.
- **If you're finding someone else's transactions and aren't using a specific duration:**
  - /wallethistory command and supply the username you're looking up transactions for.
- **If you're finding both a specific user's transactions (or your own) and are using a specific duration:**
  - /wallethistory command and supply both the username and duration in human readable format (e.g. 3 months, 1 day, etc).

## Bank Transactions:
Bank Transactions can be looked up in the bank account's GUI. Specifically, when you're in the overview GUI of the bank account, you should see a transaction history button. Something like this:
![transactions-1](https://github.com/user-attachments/assets/4a4f80a1-c307-42a8-b1ee-58e060ee08e9)

It should then open another GUI that'll pull up all the transactions your account has stored. You also have the option to search within a timeframe by clicking on the within timeframe button.
![transactions-2](https://github.com/user-attachments/assets/0293f39e-b0d8-491e-9c6d-813ea2fd76a4)