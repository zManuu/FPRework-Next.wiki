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
4. Create a database (On linux, use `mysql` -> ``create database `fp-next`;``).
4. Database
    - Import the [database blueprint](https://github.com/zManuu/FPRework-Next/blob/master/fp-next.sql) (On linux, use `mysql fp-next <fp-next.sql`).
    - To migrate from mysql to sqlite, use this python project: https://pypi.org/project/mysql-to-sqlite3/
    - Create the following environment variables:
        - ⚠ Create all of them! If you are using SQLite, still create FP_NEXT_DATABASE_HOST as the mechanism requires all of them. ⚠
        - `FP_NEXT_DATABASE_TYPE` the database-type: MYSQL, POSTGRESQL, SQLITE are supported.
        - `FP_NEXT_DATABASE_HOST` used for MYSQL, POSTGRESQL
        - `FP_NEXT_DATABASE_PORT` used for MYSQL, POSTGRESQL
        - `FP_NEXT_DATABASE_USER` used for MYSQL, POSTGRESQL
        - `FP_NEXT_DATABASE_PASSWORD` optional (-> password null) used for MYSQL, POSTGRESQL
        - `FP_NEXT_DATABASE_NAME` the db-name (when using SQLite, the path to the db-file)
5. Discord
    - Create a discord-server
    - [Create a discord-bot](https://discord.com/developers/applications/)
    - Enable all the Privileged Gateway Intents (in the bot tab)
    - Invite your bot to your server: `https://discord.com/api/oauth2/authorize?client_id={???}&permissions=8&scope=bot%20applications.commands
`
    - Create a new environment variable: `FP_NEXT_DISCORD_CLIENT_TOKEN` with the discord-client-token.
6. Change the [web-server port](server/plugins/FP-Next/config/web.json) to an unused port.
7. Start the server with the start script (`start.sh` for linux, `start.bat` for windows).

