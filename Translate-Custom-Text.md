> ### ⚠ Warning
> This is a legacy wiki entry for version `0.4.2` of the bot.
>
> **To view the most recent documentations, please visit the [official website](http://nvu.io/bots/discord-translator/#wiki/custom).**

***
<br><br><br><br>

Translates a custom message entered by user to a specific language or the server's default language.

## Command
> !translate this to `[lang]` from `[lang]`: `[msg]` 

## Parameters

* **to `[lang]`** _(optional)_  
The language to translate to, defaults to server default language.   
Accepts multiple languages for multi-translation, seperated by comma `,` - e.g: `to english, french`

* **from `[lang]`** _(optional)_   
The language to translate from, defaults to automatic detection.

* **`[msg]`** _(required)_   
The content that will be translated. Must come after the semicolon `:`

## Examples
>```
>!translate this: bonjour
>```
>```
> !translate this to spanish: hello world 
> !translate this to es: hello world 
>```
>```
> !translate this to arabic, hebrew: I love you 
> !translate this to ar, he: I love you 
>```
>```
> !translate this to german from english: how are you?
> !translate this to de from en: how are you?
>```

## Notes
* Help command for custom translation: ```!translate help custom```
* Values wrapped in brackets `[` `]` mean user input.
* `[lang]` values can be language names in English, native language names or [`ISO 639-1`](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) codes.   
For example, `german` `de` and `deutsch` will all work the same.
* Don't forget to add the custom message `[msg]` after the semicolon `:`.