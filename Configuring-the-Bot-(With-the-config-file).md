## Main Config File
To get the bot running, you'll first need to set up the main config files. The file `example-config.json` is already provided for you. To get started, rename this file to just `config.json`, then fill in your token in the `TOKEN` value.

### Milestones
Milestone channels are now part of the database and are set on a per-server basis. See [this page](https://github.com/NinjaCheetah/AhCounter/wiki/Configuring-the-Bot-(For-your-server)) for information on how to configure it in your server.

### Invite Link
If you would like a have a public invite link for your bot available (which you can see using `$invite`), fill in the `INVITE` value in `config.json`. This link should be created with the `bot` and `applications.commands` scopes on the Discord Developer Portal.

### Sleep Users
One feature of Ah Counter is it's abilit to detect people saying "sleep" and react with "🧢". (Its meant for people who aren't actually sleeping, the joke is that the bot thinks they're lying.) An example value is already provided in the example config file. Here's how you'd fill that out:

```json
#config.json
{
    "TOKEN": "<your Discord bot token>",
    "SLEEPUSERS": {
        "1": { # this can be any value, it's never read by the bot
            "ID": <Discord user ID>,
            "NAME": "<User's name, just for you to keep track of who's listed>"
        }
    }
}
```

### Bot Managers
Bot managers are users that will be given permission to alter the word tables and settings for any server. **This is a dangerous permission to grant someone, as they could cause irrecoverable data loss!** Under most most circumstances, you'd only want yourself as a manager. Here's an example of how that would look:

```json
{
    "TOKEN": "<your Discord bot token>",
    "SLEEPUSERS": {...},
    "BOT_MANAGERS": {
        "1": { # this can be any value, it's never read by the bot
            "ID": <Your Discord user ID>,
            "NAME": "<Your username, just for you to keep track of who's listed>"
        }
    }
}
```

## The Word Count File
Ah Counter now uses a database for its word counts. While this can be configured directly, it is not recommended. See [this page](https://github.com/NinjaCheetah/AhCounter/wiki/Configuring-the-Bot-(For-your-server)) for instructions on how to add or remove words that will be counted in your server.