This page covers the configuration of settings.yml. You can also see the default settings by opening the UltiEconomy jar file and viewing the settings from there (you can’t edit them inside the jar file).

If you host your server on your local machine, use UTF-8 encoding. A strong recommendation is to use Notepad++ or Visual Studio Code while on Windows, or Atom for Windows, Mac, and other platforms.

## Folder Structure
**Folders:**
- **localization** - This is where all the message files are to customize the messages from the plugin.
- **players** - This is where all player’s data (such as chat and name colors) are stored.
- **boosters** - Currency boosters are stored here.
- **currencies** - Stored currencies created in the plugin.
- **pre-defined-roles** - Pre-defined roles you create for bank accounts.
- **transactions** - Each player's transactions are stored in this folder.

**Files:**
- **data.db** - This is where all other plugin data (such as NPC podiums) are stored. **DO NOT MANUALLY MODIFY THIS FILE AS THIS IS MACHINE-GENERATED!**
- **settings.yml** - The main configuration.
- **error.log** - This file is only generated if there’s an error with our plugin. Send this file to us and we’ll fix it!
- **menus.yml** - Configurations for the different menus within this plugin.
