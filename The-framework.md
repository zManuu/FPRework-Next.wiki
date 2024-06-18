## Related Articles
[Controller End-Points](https://github.com/zManuu/FPRework-Next/wiki/Controller-End%E2%80%90Points)  
[The Database](https://github.com/zManuu/FPRework-Next/wiki/Database)  
[Required plugins](https://github.com/zManuu/FPRework-Next/wiki/...)

## General

The framework manages all the game-logic by simplifying the "back-end" code like access to the db, config files, etc.  
It is based on annotations, meaning there are a lot of annotations for you to.

## Controllers, Services

The frameworks base function is the combined use of controllers and services.  
  
**Controllers** should be the connection point between game-logic and spigot, web-server or discord.  
To setup a controller, simply create a class in the [`modules` package](https://github.com/zManuu/FPRework-Next/tree/master/source/src/main/java/de/fantasypixel/rework/modules) and use the [`Controller` annotation](https://github.com/zManuu/FPRework-Next/blob/master/source/src/main/java/de/fantasypixel/rework/framework/provider/Controller.java) on that class.

More about controllers:
[Controller End-Points](https://github.com/zManuu/FPRework-Next/wiki/Controller-End%E2%80%90Points)

**Services** however should provide the game-logic. They serve as the connection between controllers and "back-end" functionality like access to the db, config files, etc.  
They can also access on another in _service-2-service hooks_.  
To setup a service, create a class in the [`modules` package](https://github.com/zManuu/FPRework-Next/tree/master/source/src/main/java/de/fantasypixel/rework/modules) and use the [`ServiceProvider` annotation](https://github.com/zManuu/FPRework-Next/blob/master/source/src/main/java/de/fantasypixel/rework/framework/provider/ServiceProvider.java) on that class.  
This class will now act as a Service-Provider. Then you'll need to hook your created service to a controller so it can be of use.  
To do so, create a field in a controller class with the serviceProvider-type you just setup and use the [`Service` annotation](https://github.com/zManuu/FPRework-Next/blob/master/source/src/main/java/de/fantasypixel/rework/framework/provider/Service.java).

More about services:
[Service End-Points (TODO)](...)