This article will help you understand what end-points are available for controllers.

### Bukkit-Events

Controllers are able to handle minecraft (bukkit) events like PlayerJoin, PlayerDeath, etc.  
To use bukkit events, your controller class needs to implement the *bukkit listener*.  

An example:  
```java
@EventHandler
public void onPlayerJoin(PlayerJoinEvent event) {
  Player player = event.getPlayer();
  if (this.accountService.login(player.getUniqueId()))
    player.sendMessage("Du wurdest eingeloggt.");
  else
    player.sendMessage("Du konntest nicht eingeloggt werden!");
}
```

### Build-in events

There are a few build-in events controllers have access to:  
<br>[`OnEnable`](https://github.com/zManuu/FPRework-Next/blob/master/source/src/main/java/de/fantasypixel/rework/framework/events/OnEnable.java)
<br>[`OnDisable`](https://github.com/zManuu/FPRework-Next/blob/master/source/src/main/java/de/fantasypixel/rework/framework/events/OnDisable.java)
<br>[`BeforeReload`](https://github.com/zManuu/FPRework-Next/blob/master/source/src/main/java/de/fantasypixel/rework/framework/events/BeforeReload.java)<br>[`AfterReload`](https://github.com/zManuu/FPRework-Next/blob/master/source/src/main/java/de/fantasypixel/rework/framework/events/AfterReload.java)
<br><br>
An example:
```java
@OnDisable
public void onDisable() {
  this.accountService.markAllAsOffline();
}
```

### Commands

Controllers can also access commands. Those commands can currently only be issued from the server. Someday, _discord / web integration_ will be worked on too.  
To register a command-handler, simply use the [`Command` annotation](https://github.com/zManuu/FPRework-Next/blob/master/source/src/main/java/de/fantasypixel/rework/framework/command/Command.java). The method MUST have two parameters: `Player/CommandSender player/sender`, `String[] args`.  
Dont forget to register the command in the [plugin.yml](https://github.com/zManuu/FPRework-Next/blob/master/source/src/main/resources/plugin.yml# )!

An example:
```java
@Command(name = "options", aliases = {"settings", "account"})
public void optionsCommand(Player player, String[] args) {
  player.sendMessage("Deine Optionen:\n" + this.accountOptionsService.getOptions(player.getUniqueId()));
}
```

### Timers

Timers can be used by controllers. Use the [`Timer` annotation](https://github.com/zManuu/FPRework-Next/blob/master/source/src/main/java/de/fantasypixel/rework/framework/timer/Timer.java) on a method returning void.  
You can choose the delay, interval and if the timer should be executed _sync / async_.  

An example:
```java
@Timer(interval = 100, type = TimerManager.TimerType.ASYNC)
public void positionSaveTimer() {
  for (Player onlinePlayer : this.serverUtils.getOnlinePlayers()) {
    this.playerCharacterService.savePosition(onlinePlayer.getUniqueId(), onlinePlayer.getLocation());
  }
}
```

### Web

**Note: the web-framework is far from finished, there is a lot to until a production-ready build can be delivered!**  
The framework provides access to build a REST-API. This can be done by using the following annotations:  
[`WebPost`](https://github.com/zManuu/FPRework-Next/blob/master/source/src/main/java/de/fantasypixel/rework/framework/web/WebPost.java)  
[`WebGet`](https://github.com/zManuu/FPRework-Next/blob/master/source/src/main/java/de/fantasypixel/rework/framework/web/WebGet.java)  
[`WebPut`](https://github.com/zManuu/FPRework-Next/blob/master/source/src/main/java/de/fantasypixel/rework/framework/web/WebPut.java)  
[`WebDelete`](https://github.com/zManuu/FPRework-Next/blob/master/source/src/main/java/de/fantasypixel/rework/framework/web/WebDelete.java)  

Some examples:
```java
// plain get with no parameters
@WebGet(name = "index", route="/")
public WebResponse getIndexPage() {
  return new WebResponse(200, "Hello world!");
}

// get with parameters
// note: in the route parameter, you don't need to put an extra {id}
@WebGet(name = "account-get-lastlogindatetime", route="/account/")
public WebResponse getAccountLastLoginDateTime(String accountId) {
  try {
    Account account = this.accountService.getAccountById(accountId);
    String lastLoginDatetime = account.getLastLoginDatetime();
    return new WebResponse(200, lastLoginDateTime);
  } catch (IllegalArgumentException ex) {
    return new WebResponse(404, "No account with this id found.");
  }
}

// post
@WebPost(name = "post-account", route="/account/")
public WebResponse postAccount(PostAccountBody postAccount) {
  try {
    Account account = this.accountService.createAccount(postAccount);
    return new WebResponse(201, account);
  } catch (IllegalArgumentException ex) {
    return new WebResponse(400, ex.getMessage());
  }
}
```