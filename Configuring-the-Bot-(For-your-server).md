### Important
This is for configuring the bot on a per-server basis! If you're self-hosting and looking for global settings, see [this page](https://github.com/NinjaCheetah/AhCounter/wiki/Configuring-the-Bot-(With-the-config-file)).

## Slash commands
Ah Counter uses Discord slash commands to handle managing server settings and words. These commands are available to everyone with the `Manage Server` (also known as `manage_guild`) permission, as well as all of the bot managers set in the config file.

### /addword
**Usage:** `/addword <word> <regex>`

This is the basic command that handles adding new words to your server's table. All you need to supply is the word (this is what gets shown when you run `$count`) and the regex that will be used to identify this word in a message.

### /delword
**Usage:** `/delword <word>`

This is the basic command that handles removing words from your server's table. All you need to supply is the word that you want to remove. If you're unsure what the word is, run `$count` first, as those words are what you need to enter to remove them.

### /set_milestone_channel
**Usage:** `/set_milestone_channel <channel ID, 0 or 1>`

This is the command that sets the channel where milestone messages will be sent. You must enter a valid Discord channel ID, 0 or 1. Setting this value to 0 completely disables milestone messages. Setting this value to 1 will make the bot send milestone messages to the channel that the milestone was triggered from.