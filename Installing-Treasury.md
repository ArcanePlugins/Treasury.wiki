# Page Information

<table>
    <tr>
        <th>Page Completion</th>
        <th>Valid as of</th>
        <th>Notes</th>
    </tr>
    <tr>
        <td>🟢 100%</td>
        <td>v1.1.2</td>
        <td>None</td>
    </tr>
</table>

> ⚠️ Do not use `/reload` or `/plugman`. These break **many** plugins (possibly even your server software), it is suggested that you do not risk damaging the data and operation of your server's plugins by using these. No support will be given to users who experience issues after running these commands.

# Installing Treasury

Follow these steps in order:

* Download the latest version of the **Treasury** plugin:
  * Bukkit/Spigot/Paper/etc Servers: [Download from SpigotMC.org](https://www.spigotmc.org/resources/99531/).
  * BungeeCord/Waterfall/IvanCord/Velocity proxies: [Download from ci.mrivanplays.com](https://ci.mrivanplays.com/job/Treasury/)/[Download from CodeMC](https://ci.codemc.io/job/lokka30/job/Treasury/).
* Move the downloaded file into your server's `/plugins/` directory.
* Ensure you have a suitable economy provider plugin installed. If you are unsure, feel free to [contact our support](https://github.com/lokka30/Treasury/wiki/Contact-Treasury's-Support-Team) and we can recommend you some.
* Re-start / start your server.
* Done! You may edit the configuration files, located in the `/plugins/Treasury/` directory, if you wish.

# Updating Treasury

Follow the exact same steps as the installation process, **except**, before you start, simply delete the previous Treasury `.jar` file in the `/plugins/` directory. If there are any changes to the configuration, it is highly likely that Treasury will automatically update your files, although if not, it will be clearly stated in the update log.

> You can also use the `/treasury downloadLatest` command, but this will install the latest **development** version of Treasury. If you want to go stable, manual installation is highly recommended. 

# Uninstalling Treasury

* Stop your server, if it is running.
* Delete the `Treasury` directory in the `/plugins/` directory. This will delete all of Treasury's configuration files.
* Delete Treasury's `.jar` file from the `/plugins/` directory. This will delete the Treasury plugin itself.