## Main Config File
To get the bot running, you'll first need to set up the main config files. First, you'll need to create it. Create a file named `config.json` in in the root folder of the bot- this is also where `bot.py` is located.

The main value that you need is your Discord bot's token. If you've gotten here, you should have one already. An Example is provided below.

```json
# config.json (do not include this)
{
    "TOKEN": "<your Discord bot token>"
}
```

### Milestones
To get milestone messages in a dedicated channel, rather than the one where the last word was detected, you need to set a Discord channel ID. The bot must be in the server that has this channel. An example of how you'd do this:

```json
#config.json
{
    "TOKEN": "<your Discord bot token>",
    "MILESTONE_CHANNEL": <Discord channel ID>
}
```

Note that as of bot v1.4, this value is not optional. In v1.5 and later it will be.

### Sleep Users
One feature of Ah Counter is it's abilit to detect people saying "sleep" and react with "🧢". (Its meant for people who aren't actually sleeping, the joke is that the bot thinks they're lying.) To tell the bot who to watch, you need to add values to `SLEEPUSERS`. Here's how you'd add one:

```json
#config.json
{
    "TOKEN": "<your Discord bot token>",
    "MILESTONE_CHANNEL": <Discord channel ID>,
    "SLEEPUSERS": {
        "1": { # this can be any value, it's never read by the bot
            "ID": <Discord user ID>,
            "NAME": "<User's name, just for you to keep track of who's listed>"
        }
    }
}
```

## The Word Count File
coming soon
