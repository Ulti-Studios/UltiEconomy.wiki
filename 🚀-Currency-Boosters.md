Currency Boosters allow players to receive extra currency for a certain amount of time. These boosters can be given to specific players or to everyone.

How to create/remove boosters?:
Use the **/ueconomy boosters toggle** command and supply it with the name of the booster. This is the same command you can use to remove the booster.

## Configuring Boosters:
All created boosters are located inside the boosters folder in its own .yml file. From there, you can configure the booster's display name, what currencies it applies to, the default display, etc. You can learn more about these settings below.

<details>
  <summary><b>Settings</b></summary>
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

# Conditions
We offer various kinds of conditions for boosters. From permissions, to having a minimum balance in your wallet, to the time of day, we try to offer condition types made already to ease configuration.

However, if you know JavaScript, you can make your own conditions using Spigot API. More info about this is down below this page.

>[!NOTE]
> A default permission condition is made when the booster is created, which can be removed. This is to give you an idea of how to configure this system.

## Premade Condition Types & Example Configuration:
### Permission:
**Description**: Requires the player to have a specific permission node to be eligible for the booster.
```
- Type: "permission"
  Permission: "example.permission"
Description: Requires the player to have a minimum balance of the specified currency in their wallet, bank accounts, or both.
```

### Balance:
**Description**: Requires the player to have a minimum balance of the specified currency in their wallet, bank accounts, or both.
```
- Type: "balance"
  Required_Balance: 100
  Currency_ID: 1 # This will require, in this case, 100 of the currency with the ID of 1.
  Balance_Type: "wallet" # Allows either wallet, bank, or total.
Description: Requires the real-life time to be a certain time.
```

### Time:
**Description**: Requires the player to have a minimum balance of the specified currency in their wallet, bank accounts, or both.
```
- Type: "time"
  Times:
  - "00:00:00" # Use 00:00:00 - 23:59:59 formatting.
  Days_Of_Week: [] # The days of week for the booster (e.g Sunday, Monday, etc).
  Days_Of_Month: [] # The days of month the booster can be applied for.
Description: Requires the real-life time to be between two configured times.
```

### Time Range:
**Description**: Requires the real-life time to be between two configured times.
```
- Type: "time_range"
  First_Time: "14:00:00" # Use 00:00:00 - 23:59:59 formatting.
  Second_Time: "15:00:00"
  Days_Of_Week: [] # The days of week for the booster (e.g Sunday, Monday, etc).
  Days_Of_Month: [] # The days of month the booster can be applied for.
Description: This condition will be marked as met when a configured chance is successful.
```

### Chance:
**Description**: This condition will be marked as met when a configured chance is successful.
```
- Type: "chance"
  Chance: 75.0 # Must be between 0.0 and 100.0.
Description: This condition will be marked as met when the player is inside a list of whitelisted worlds.
```

### World:
**Description**: This condition will be marked as met when the player is inside a list of whitelisted worlds.
```
- Type: "world"
  Allowed_Worlds:
  - "world"
  - "demo"
```
  
## JavaScript Conditions
This kind of condition is unique, and because of that, it requires its own section. As mentioned above, this condition type allows you to create your own conditions using the Spigot API.

>[!WARNING]
> This section requires at least basic knowledge of JavaScript/Java (or at least knowing how to research and test and adjust others' JavaScript code to suit your needs). We use the Nashorn Engine for scripts and there's an <a href="https://www.oracle.com/technical-resources/articles/java/jf14-nashorn.html" target="_blank">Official Tutorial</a> available. 

>[!NOTE]
> In your variables, you can use the player variable to access methods from the Bukkit Player class. Your methods available will depend on your server's version.

One-liner scripts that return a Boolean (true or false) have an easy configuration as you can just place in a normal string. For example:
```
- Type: javascript
  Script: "player.getItemInHand().getType().toString().equalsIgnoreCase('IRON_SWORD');"
```
However, if your script will be more than one line, then you'll need to format things differently.

>[!NOTE]
> Regardless of whether your script is a one-liner or has multiple lines, your script must evaluate to a Boolean. Otherwise, an error is thrown.

### Formatting Multi-line Scripts:
For multi-line scripts, you'll need to use **|-** at the start of your script and then type multiple lines after that. For instance:
```
- Type: javascript
  Script: |-
    function runScript() {
      var disallowedGameModes = ["CREATIVE", "SPECTATOR"];
      
      // indexOf() > -1 checks if the element isn't in the array.
      if (disallowedGameModes.indexOf(player.getGameMode().toString()) > -1)
        return false;
                
      return !player.isInvulnerable();
    }

    runScript();
```
Inside here, we check if the player's gamemode is blacklisted, and if so, return false. Then, if the player isn't invulnerable, then we return true and mark the condition as met. Otherwise, we'll return false and mark the condition as unsatisfied.

### Security:
Running JavaScript code as shown here can allow anyone who can access disk files run commands with OP permissions. However, the good news is that with UltiEconomy, this rather means only those who can access your server files can modify and run this kind of code.

So in reality, there's no greater security threat that this system poses than giving access to your server files to someone who's not supposed to have access. With that in mind, be sure to only give access to your server files to people you trust.