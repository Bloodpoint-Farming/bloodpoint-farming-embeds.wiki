You can create your own bot and test server to push changes directly from your development environment.

1. Create your own discord server
2. Create your own bot at https://discord.com/developers/applications. Configure:
    - Installation
        - Installation Contexts
            - ✅ Guild Install
        - Default Install Settings
            - Scopes: `bot`
            - Permissions `Attach Files` `Embed Links` `Manage Messages` `Read Message History` `Send Messages` `View Channels`
3. Add the bot your server using the Installation > Install Link
4. Copy [.env](https://github.com/Bloodpoint-Farming/bloodpoint-farming-embeds/blob/main/.env) to `.env.local`. Fill in your BOT_TOKEN (Bot > Reset Token) and GUILD_ID from your server in `.env.local`.
5. `npm sync`
