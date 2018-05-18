> ### ⚠ Warning
> This is a legacy wiki entry for version `0.4.2` of the bot.
>
> **To view the most recent documentations, please visit the [official website](http://nvu.io/bots/discord-translator/#wiki/last).**

***
<br><br><br><br>

Translates last message chain(s) in channel. A chain is a collection of messages by the same author, to keep things simple.

## Command
> !translate last `[n]` to `[lang]` from `[lang]` 

## Parameters

* **`[n]`** _(optional)_   
The count of last messages in channel to translate. Defaults to 1 (last message).   
If you want to translate the 3rd last message only, then you can add a minus sign `-` before the number:   
`!translate last 3` means **all** last three messages, while `!translate last -3` translates **third** last message only.

* **to `[lang]`** _(optional)_  
The language to translate to, defaults to server default language.   
Accepts multiple languages for multi-translation, seperated by comma `,` - e.g: `to english, french`

* **from `[lang]`** _(optional)_   
The language to translate from, defaults to automatic detection.

## Examples
>```
>!translate last
>```
>```
> !translate last to spanish
> !translate this to es
>```
>```
> !translate last 5 to german from french
> !translate last 5 to de from fr
>```
>```
> !translate last -4 to hindi, chinese
> !translate last -4 to hi, ch
>```

## Notes
* Help command for last message(s) translation: ```!translate help last```.
* Values wrapped in brackets `[` `]` mean user input.
* `[lang]` values can be language names in English, native language names or [`ISO 639-1`](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) codes.   
For example, `german` `de` and `deutsch` will all work the same.
* Multi-translation is disabled when translating more than 1 message at once. (`!translate last 10 to en, de, ar`)
* Messages by bots are ignored.
* Command messages are also ignored.