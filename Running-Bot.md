You can run your own instance/clone of this bot by hosting it on your own machine/server - it will have a separate database and stats.

## Requirements
* NPM
* Node 8.0+
* Basic knowledge of CLI/bash
* Discord bot profile (created through [Discord developers' page](https://discordapp.com/developers/applications/me))

## Libraries
The bot uses the following main libraries to operate:
* [discord.js](https://discord.js.org/#/) - main library for discord client
* [sqlite3](https://www.npmjs.com/package/sqlite3) - storing data/stats
* [webhook-discord](https://www.npmjs.com/package/webhook-discord) - logger
* [google-translate-api](https://www.npmjs.com/package/google-translate-api) - translations
* [gulp](https://gulpjs.com/) - build system

## Running Bot
1. Clone repo from git
2. Run `npm install`
3. Update `src/core/auth.example.js` with your information then rename file to `src/core/auth.js`
4. Run `gulp` or `npm run build` to build
5. Run `node build/bot` or `npm run start` to start bot
6. Add bot to your server through OAuth2 (https://discordapp.com/developers/docs/topics/oauth2)

## Development
Use `gulp watch` or `npm run dev` for active development (auto lint, build).   
You may uncomment the commented `console.log`s during development to get a clearer picture of bot proccessing.