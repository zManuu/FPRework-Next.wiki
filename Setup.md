This article is supposted to document the workflow of setting up the project for dev & prod envoirements.  
I have a few points you should follow to ensure a clean setup:

## Required

Make sure you have access to the following tools, runtimes:

1. **java & maven**. Currently, **java 17** is used
2. [**spigot build-tools**](https://hub.spigotmc.org/jenkins/job/BuildTools/lastSuccessfulBuild/artifact/target/BuildTools.jar)
3. **SSH-Key for github** (to generate one, use `ssh-keygen -t rsa -C "<EMAIL>"`)
4. A MySQL / MariaDB / PostgreSQL / SQLite database

## Setup

Follow those steps first before setting up a new server:

1. Run the spigot build-tools with `java -jar BuildTools.jar --rev 1.19.4`. (1.19.4 is the currently supportet minecraft version)
2. Copy the generated ```spigot-1.19.4.jar``` to the [server directory](/server/).
3. Build the plugin with the maven goal ```package```.
4. [**Database**](https://github.com/zManuu/FPRework-Next/wiki/Database#setup)
5. Discord
    - Create a discord-server
    - [Create a discord-bot](https://discord.com/developers/applications/)
    - Enable all the Privileged Gateway Intents (in the bot tab)
    - Invite your bot to your server: `https://discord.com/api/oauth2/authorize?client_id={???}&permissions=8&scope=bot%20applications.commands
`
    - Create a new environment variable: `FP_NEXT_DISCORD_CLIENT_TOKEN` with the discord-client-token.
6. Dependencies
    - [Citizens](https://ci.citizensnpcs.co/job/Citizens2/3948/) must be downloaded and placed into the plugins directory.
7. Change the [web-server port](https://github.com/zManuu/FPRework-Next/blob/master/server/plugins/FP-Next/config/web.json) to an unused port.
8. Start the server with the start script (`start.sh` / `start.bat`).

