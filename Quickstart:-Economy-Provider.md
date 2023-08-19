This page is `incomplete` and `valid` as of Treasury `v2.0.0`.

***

So, you've got a plugin which directly controls the virtual economy of a server? Something along the lines of [Polyconomy](https://github.com/ArcanePlugins/Polyconomy/), [TheNewEconomy](https://github.com/TheNewEconomy/EconomyCore), or [PlayerPoints](https://www.spigotmc.org/resources/playerpoints.80745/)?

#### Not the page you were looking for? Perhaps your plugin was just an [Economy Consumer](https://github.com/ArcanePlugins/Treasury/wiki/Quickstart:-Economy-Consumer)? Otherwise, [click here to go back](https://github.com/ArcanePlugins/Treasury/wiki/Quickstart).

***

Let's get started integrating it with Treasury!

Basically, there are plugins which server admins may install that want to interact with your economy plugin through Treasury. What you'll need to do is implement the required economy provider code understood by Treasury (see the [EconomyProvider](https://github.com/ArcanePlugins/Treasury/blob/dev/2.0.0/api/src/main/java/me/lokka30/treasury/api/economy/EconomyProvider.java) interface). 

Once you've implemented the EconomyProvider interface and hooked it into your economy provider's database, you'll need to register it so that Treasury knows it exists. 

```java
final EconomyProvider econProvider = /* instantiate your economy provider */;

// register the service with Treasury
ServiceRegistry.INSTANCE.registerService(
    EconomyProvider.class,
    econProvider,
    "MyPluginNameHere",
    ServicePriority.NORMAL
);
```

### This page is incomplete

Please contact us if you need a help at all. :)