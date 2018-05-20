[View commit history on GitHub](https://github.com/munelear/discord-translator/commits/master)

### `v.0.5.0` - 20 May 2018

* **Changes**:
   
   * Forked last available public version for personal use

### `v.0.4.1 Beta` - 19 Jan 2018

* **Changes**:

   * Updated wiki links in help message
   * Added Sharding Manager
   * Logs overhaul
   * Stability improvements

### `v.0.4.0 Beta` - 18 Jan 2018

* **New**: major update

   * Core library updated to discord.js `11.3`
   * Set border color of messages as user's highest role in guild
   * Added short prefix (`!t`)
   * Added `invite` command (`!t invite`)
   * Internal performance improvement

* **Deprecation:**

   * Disabled Google Translate link embedding (let us know if you wish to have it back)
   * Disabled random tip message
   * Disabled typing indicators
   * Disabled command ignoring (add `!i` at end of message instead)

* **Bugfixes:**

   * Fixed problem with sending some emojis and attachments in auto translated channels.
   * Fixed flag reactions for old messages
   * Fixed the `minus` reaction issue


### `v.0.3.9 Beta` - 4 Jan 2018

* **New**: Ignore general bot commands from being translated
* **Bugfixes:** Regex pattern for commands

### `v.0.3.8 Beta` - 25 Dec 2017

* **New**: Translates messages by flag reactions

### `v.0.3.7 Beta` - 21 Dec 2017

* **New**: Version command (`!translate version`)

### `v.0.3.6 Beta` - 19 Dec 2017

* **New**: Patreon link in help message

### `v.0.3.3 Beta` - 15 Dec 2017

* **Bugfixes:** Handle write permission in auto channels

### `v.0.1 Alpha` - 31 Oct 2017

* Initial build
