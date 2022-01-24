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
The other main way to configure the bot is to add to the word count file, named `counters.json`. Note that all the same rules apply for the development mode file `devcounters.json`.

On first run, this file will be automatically created and will count the word "Ah" be default. Fortunately it's easy to add new words. It is recommended that you let the bot count a single "Ah" so that the file is saved to, as the bot's code will reformat the file and make it nicer to read. Once that's done, the file will look like the example below.

```json
#counters.json (do not include this)
{
    "Ah": {
        "regex": "ah",
        "display": "Ah",
        "count": 1
    }
}
```

The easiest way to add a new word is to copy and paste this entry and then change the values. The value at the top can be anything, it's just used for you to identify the word. The "display" value is the value used in the `$count` message on the Discord side of things. "regex" is the string that you want to be used to try and identify your word. Case doesn't matter here as the code ignores it. Most of the time this can just be the word, but if that doesn't work you might need some knowledge of regex to fix it. If you, for example, wanted to count the word GitHub, it would look something like this:

```json
#counters.json 
{
    "Ah": {
        "regex": "ah",
        "display": "Ah",
        "count": 1
    },
    "GitHub": {
        "regex": "github",
        "display": "GitHub",
        "count": 0
    }
}
```