This page is complete and valid as of Treasury v2.0.0.

> So, you're a developer who's looking to integrate your plugin with Treasury? Fantastic - here's a quick-start guide to get you going!

## First Step

First of all, you'll need to import Treasury's API module into your project. [See instructions here if you're using Maven or Gradle](https://github.com/ArcanePlugins/Treasury/wiki/API-Dependency-Guide#maven-1). Note that Treasury's API shouldn't be shaded into your plugin, it should assume that it has been provided already (`<scope>provided</scope>`). If your server software (e.g. Bukkit/Spigot/Paper) requires you to declare dependencies and soft-dependencies (e.g. in `plugin.yml`), make sure to declare those.

Once that's all done, you can learn how to implement what you're after below.

## Quickstart Guides

<div align="center">

<table>
<tr>
    <th>Quickstart: <u>Economy Consumer</u></th>
</tr>
<tr>
    <td><i>My plugin integrates with the existing virtual economy of a server (e.g., ChestShop, JobsReborn, DailyReward, etc.)</i></td>
</tr>
<tr>
    <td><a href="https://github.com/ArcanePlugins/Treasury/wiki/Quickstart:-Economy-Consumer"><b>Click to view guide</b></a></td>
</tr>
</table>

<table>
<tr>
    <th>Quickstart: <u>Economy Provider</u></th>
</tr>
<tr>
    <td><i>My plugin forms the core of a server's virtual economy (e.g., Polyconomy, TheNewEconomy, iConomy, etc.)</i></td>
</tr>
<tr>
    <td><a href="https://github.com/ArcanePlugins/Treasury/wiki/Quickstart:-Economy-Provider"><b>Click to view guide</b></a></td>
</tr>
</table>

<table>
<tr>
    <th>Quickstart: <u>Treasury Events</u></th>
</tr>
<tr>
    <td><i>I want access to a powerful platform-independent events system</i></td>
</tr>
<tr>
    <td><a href="https://github.com/ArcanePlugins/Treasury/wiki/Quickstart:-Treasury-Events"><b>Click to view guide</b></a></td>
</tr>
</table>

<table>
<tr>
    <th>Quickstart: <u>Treasury Services</u></th>
</tr>
<tr>
    <td><i>I want access to a powerful platform-independent service registry system</i></td>
</tr>
<tr>
    <td><a href="https://github.com/ArcanePlugins/Treasury/wiki/Quickstart:-Treasury-Services"><b>Click to view guide</b></a></td>
</tr>
</table>

</div>
