Currency Boosters allow players to receive extra currency for a certain amount of time. These boosters can be given to specific players or to everyone.

How to create/remove boosters?:
Use the **/ueconomy boosters toggle** command and supply it with the name of the booster. This is the same command you can use to remove the booster.

## Configuring Boosters:
All created boosters are located inside the boosters folder in its own .yml file. From there, you can configure the booster's display name, what currencies it applies to, the default display, etc. You can learn more about these settings below.

<details>
  <summary>Settings</summary>
  - <b>Display Name</b>: Self-explanatory.<br>
- <b>Currency IDs</b>: The IDs of the currencies to allow this booster for.<br>
- <b>Type</b>: The type of booster (either adder or multiplier).<br>
- <b>Factor</b>: The amount to add or multiply (e.g. a factor of 2 for a multiplier booster means the currency will double).<br>
- <b>Duration</b>: The length of time for the booster. This is a default and can be overridden when giving the booster.<br>
- <b>Conditions</b>: What are the requirements to be eligible for this booster? See more details about configuring this in the Conditions subpage.<br>
</details>

## Giving Boosters:
Use the **/ueconomy boosters give** command, supplying the target (player's name or all for the entire server), the name of the booster, and a duration if you want to override the default.

## Taking Boosters:
Use the **/ueconomy boosters take** command, supplying the target (player's name or all for the entire server), and the name of the booster.

## List Boosters:
You can also list boosters using the **/ueconomy boosters list** command. You can add the active parameter if you want to list active boosters specifically instead of all the boosters created.