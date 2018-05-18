> ### ⚠ Warning
> This is a legacy wiki entry for version `0.4.2` of the bot.
>
> **To view the most recent documentations, please visit the [official website](http://nvu.io/bots/discord-translator/#wiki/stats).**

***
<br><br><br><br>

This command will show the statistics of the bot and your server including number of total translations, active automatic translation tasks and the default translation language.

## Command

> !translate stats [server/global]

## Parameters

**`[server/global]`** _(optional)_   
Display stats only for server or only for global bot. Defaults to both.

## Examples
Show stats for **both** global bot and current server
>```
>!translate stats
>```
Show stats of the **bot** only
>```
>!translate stats global
>```
Show stats of **current server** only
>```
>!translate stats server
>```

## Notes
* Help command: ```!translate help misc```.
* Server stats cannot be displayed if requested through a direct/private message with bot - you must call it from a server channel.
