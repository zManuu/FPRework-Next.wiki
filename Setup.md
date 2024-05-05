How does the setup for the server work?  
I have a few points you should follow to ensure a clean setup:

1. Install the [spigot build-tools](https://hub.spigotmc.org/jenkins/job/BuildTools/lastSuccessfulBuild/artifact/target/BuildTools.jar).
2. Run the command ```java -jar BuildTools.jar --rev 1.19.2``` to start the building process.
   ```1.19.2``` represents the minecraft version, the plugin currently runs on 1.19.2.
3. Copy the generated ```spigot-1.19.2.jar``` to the [server directory](/server/).
4. Build the plugin with the maven goal ```package```.
5. Import the [database](https://github.com/zManuu/FPRework-Next/blob/master/fp-next.sql).
6. Change the [database connection settings](server/plugins/FP-Next/config/database.json) to connect to your MySQL db.
7. Change the [web-server port](server/plugins/FP-Next/config/web.json) to an unused port.
8. Start the server with the [start script](/server/start.bat).