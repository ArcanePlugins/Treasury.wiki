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

There are a few things you may want to add in your code. Firstly, check if Treasury is enabled on the server prior to accessing its APIs:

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

Secondly, create a method which accesses the primary economy provider loaded on the server:

```java
// Retrieves the primary economy provider registered through Treasury.
// If no registration is found, a runtime exception is thrown.
// 'why create a method for this rather than just locating and storing the instance once?' -> the preferred economy provider can change over time if the server owner decides, best to keep it safe and just retrieve the preferred economy provider whenever we need to access it.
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

Lastly, let's learn how to access a player account and manipulate their balance:

```java
// handles logic when players join the server
@EventHandler
public void onJoin(final PlayerJoinEvent event) {
    final Player player = event.getPlayer();
  
    // if the player has joined for the first time, award their newbie bonus.
    if(!player.hasPlayedBefore()) {
        awardNewbieBonus(player);
    }
}

// awards newbie bonuses to players.
// specifically, this bonus is $100 in whichever the primary currency the economy provider has set.
// only meant to be applied to players who haven't joined the server previous to their current session.
private void awardNewbieBonus(final Player player) {
    // before we can give the player $100, we need to figure out a few things:
    //  - if Treasury is installed on the server so we can update their balance in the first place
    //  - the instance of the primary economy provider on the server
    //  - the player's associated PlayerAccount
    //  - the economy provider's primary balance

    // let's make sure Treasury is installed
    if(!useTreasury) {
        // server admin has already been warned Treasury integration is disabled, so just return silently here
        return;
    }

    // let's get the economy provider instance. conveniently we have the method from earlier...
    final EconomyProvider ecoProvider = getPrimaryEcoProvider();

    // fantastic, let's now get the player's economy PlayerAccount...
    ---- TO BE CONTINUED ---

    // and now let's deposit $100...
    ---- TO BE CONTINUED ---
    
    // let's send them a message so they know their account has been updated
    player.sendMessage(ChatColor.AQUA + "Welcome to the server! You have been awarded $100 for your first join.");
}
```