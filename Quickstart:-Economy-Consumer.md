This page is incomplete and valid as of Treasury v2.0.0.

***

*Just to make sure you're at the right guide...*

#### Integrating your *economy consumer* plugin with Treasury?

An economy *provider* is a plugin which facilitates the virtual economy of a server. All other plugins interacting with the existing virtual economy set up by the *provider* plugin(s) installed are considered *economy consumers* instead.

<details>
<summary><i>I'm still not sure... help!</i></summary>

> For instance, plugins like *Polyconomy*, *TheNewEconomy*, and *iConomy* would ***not*** be considered *consumers*, rather, *providers*, as they facilitate the virtual economy of a server. They store each player's balances in their own database and control the whole virtual economy. Some economy providers choose to also contain features like *economy consumer* plugins; it's possible to be both at the same time.
>
> Instead, plugins like *JobsReborn*, *ChestShop*, and *DailyRewards* ***would*** be considered *consumers*, as they don't facilitate the economy, they just utilise an economy which is already provided for them. They don't hold player's balances and other data, only requesting modifications to it whenever needed (such as withdrawing $50 when a player buys an iron ingot at a shop).
>
> If you're still confused, [contact us](https://github.com/ArcanePlugins/Treasury/wiki/Contact-Treasury's-Support-Team) and we'll let you know. :)

</details>

#### [Is this page not what you were after? Click here to go back.](https://github.com/ArcanePlugins/Treasury/wiki/Quickstart)

***

If you've kept reading, looks like your plugin is an *economy consumer* plugin, which will need to access the existing economy provider and issue it with requests to view and manage the account data it maintains. For instance, if you've got a Shop plugin, you'll almost certainly need to deposit and withdraw money from players' balances.

Before we continue, make sure you've already imported the Treasury API into your project, explained at the top of the [Quickstart main page](https://github.com/ArcanePlugins/Treasury/wiki/Quickstart).

The remainder of this guide assumes you're developing for the Bukkit platform; instructions are similar for other platforms too.

There are a few things you may want to add in your code:

1. Check if Treasury is enabled on the server prior to accessing its APIs:

```java
// global variable you can use throughout your project so that all code using the Treasury APIs can check this first.
// (recommendation: make it private and use getter and setter methods)
boolean useTreasury = false;

// in your onEnable method, you can add something like this:
if(Bukkit.getPluginManager().isPluginEnabled("Treasury")) {
    useTreasury = true;
} else {
    getLogger().warning("Treasury is not installed; disabling its integration.");
}
```

2. Create a method which accesses the primary economy provider loaded on the server:

```java
// Retrieves the primary economy provider registered through Treasury.
// If no registration is found, a runtime exception is thrown.
@NotNull
public EconomyProvider getPrimaryEcoProvider() {

    // Try to find an economy provider service registration.
    final Optional<Service<EconomyProvider>> serviceOpt = ServiceRegistry.INSTANCE.serviceFor(EconomyProvider.class);

    // Require an economy provider to be registered as a service before continuing.
    if(serviceOpt.isEmpty()) {
        throw RuntimeException("Expected an Economy Provider to be registered through Treasury; found none");
    }

    // Get the service instance from the optional, then get the economy provider from the service object.
    return serviceOpt.get().get();
}
```

3. Let's learn how to access a player account and manipulate their balance.

### ... Work in Progress ...