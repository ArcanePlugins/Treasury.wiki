`This page is complete and is valid as of Treasury v2.0.0.`

# Notes

<details>
    <summary>Table Keys</summary>
    <blockquote>
        <ul>
            <li><code>🟢</code> - substantial.</li>
            <li><code>🟡</code> - partial.</li>
            <li><code>🟠</code> - limited.</li>
            <li><code>🔴</code> - none / very limited.</li>
            <li><code>❓</code> - unsure / not tested.</li>
        </ul>
    </blockquote>
</details>

# Minecraft Versions

<details>
    <summary>Table Headings</summary>
    <blockquote>
        <ul>
            <li><code>Minecraft Version</code> - the specific Minecraft version noted.</li>
            <li><code>Compat Status</code> - how compatible Treasury is with the Minecraft version.</li>
            <li><code>Support Status</code> - how much support Treasury users can expect to receive when running Treasury using the Minecraft version.</li>
            <li><code>Comment</code> - a general comment on the ratings given.</li>
        </ul>
    </blockquote>
</details>

<table>
    <tr>
        <th>Minecraft Version</th>
        <th>Compat Status</th>
        <th>Support Status</th>
        <th>Comment</th>
    </tr>
    <tr>
        <td>Newer, unlisted versions</td>
        <td>❓</td>
        <td>🟢</td>
        <td>Should run perfectly, although, they are untested.</td>
    </tr>
    <tr>
        <td>1.16.x - 1.20.x</td>
        <td>🟢</td>
        <td>🟢</td>
        <td>Fully operational</td>
    </tr>
    <tr>
        <td>1.7.x - 1.15.x</td>
        <td>🟢</td>
        <td>🟢</td>
        <td>RGB colors not available (feature was added in MC 1.16)</td>
    </tr>
    <tr>
        <td>1.6.x and older</td>
        <td>❓</td>
        <td>🔴</td>
        <td>Not supported - prehistoric versions, update your server</td>
    </tr>
</table>

# Java Versions

<details>
    <summary>Table Headings</summary>
    <blockquote>
        <ul>
            <li><code>Java Versions</code> - the specific Java version(s) noted.</li>
            <li><code>Compat Status</code> - how compatible Treasury is with the Java version(s).</li>
            <li><code>Support Status</code> - how much support Treasury users can expect to receive when running Treasury using the Java version(s).</li>
            <li><code>Comment</code> - a general comment on the ratings given.</li>
        </ul>
    </blockquote>
</details>

<table>
    <tr>
        <th>Java Version</th>
        <th>Compat Status</th>
        <th>Support Status</th>
        <th>Comment</th>
    </tr>
    <tr>
        <td>Java 8 and newer</td>
        <td>🟢</td>
        <td>🟢</td>
        <td>Fully operational</td>
    </tr>
    <tr>
        <td>Java 7 and older</td>
        <td>🔴</td>
        <td>🔴</td>
        <td>Nobody runs Java 7 anymore, get updated :)</td>
    </tr>
</table>

# Server Software

<details>
    <summary>Table Headings</summary>
    <blockquote>
        <ul>
            <li><code>Server Software</code> - the specific server software noted.</li>
            <li><code>Compat Status</code> - how compatible Treasury is with the server software.</li>
            <li><code>Support Status</code> - how much support Treasury users can expect to receive when running Treasury using the server software.</li>
            <li><code>Comment</code> - a general comment on the ratings given.</li>
        </ul>
    </blockquote>
</details>

<table>
    <tr>
        <th>Server Software</th>
        <th>Compat Status</th>
        <th>Support Status</th>
        <th>Comment</th>
    </tr>
    <tr>
        <td>SpigotMC, PaperMC, PurpurMC</td>
        <td>🟢</td>
        <td>🟢</td>
        <td></td>
    </tr>
    <tr>
        <td>Tuinity, Airplane, and other forks of SpigotMC</td>
        <td>🟢</td>
        <td>🔴</td>
        <td>Should work perfectly fine, but we can't provide support for these</td>
    </tr>
    <tr>
        <td>CraftBukkit</td>
        <td>🟡</td>
        <td>🔴</td>
        <td>Works (except for RGB colors) but is not supported, switch to PaperMC</td>
    </tr>
    <tr>
        <td>BungeeCord, Waterfall, Ivancord</td>
        <td>🟢</td>
        <td>🟢</td>
        <td></td>
    </tr>
    <tr>
        <td>BungeeCord Forks and Waterfall Forks</td>
        <td>🟢</td>
        <td>🔴</td>
        <td>Should work perfectly fine, but we can't provide support for these</td>
    </tr>
    <tr>
        <td>Velocity</td>
        <td>🟢</td>
        <td>🟢</td>
        <td></td>
    </tr>
    <tr>
        <td>Sponge</td>
        <td>🟢</td>
        <td>🟢</td>
        <td></td>
    </tr>
    <tr>
        <td>Minestom</td>
        <td>🟢</td>
        <td>🟢</td>
        <td></td>
    </tr>
    <tr>
        <td>Unlisted Non-Bukkit-Based Software</td>
        <td>🔴</td>
        <td>🔴</td>
        <td>No. Please let us know if you would like us to add implementations for certain platforms.</td>
    </tr>
    <tr>
        <td>'Plugins + Mods' Server Software (Cauldron, Mohist, Magma, etc)</td>
        <td>❓</td>
        <td>🔴</td>
        <td>Zero support will be provided to users who use software which tries to add Bukkit plugin support on Forge servers, such as Magma, Cauldron, and Mohist. They are renown for breaking plugins in unusual ways. So long they have properly implemented the content we use from the Bukkit API, Treasury should work perfectly.</td>
    </tr>
</table>

# Other Plugins

Any unlisted plugins can be assumed to be compatible. As we find incompatible plugins we will add them to this list.

Since Treasury is a library plugin, it is unlikely for any of your plugins to be incompatible with it.

<details>
    <summary>Table Headings</summary>
    <blockquote>
        <ul>
            <li><code>Plugin</code> - the name(s) of the plugin(s).</li>
            <li><code>Compat Status</code> - how compatible Treasury is with the plugin(s).</li>
            <li><code>Support Status</code> - how much support Treasury users can expect to receive when running Treasury in combination with the plugin(s).</li>
            <li><code>Comment</code> - a general comment on the ratings given.</li>
        </ul>
    </blockquote>
</details>

<table>
    <tr>
        <th>Plugin</th>
        <th>Compat Status</th>
        <th>Support Status</th>
        <th>Comment</th>
    </tr>
    <tr>
        <td>Other libraries e.g. Vault & Reserve</td>
        <td>🟢</td>
        <td>🟢</td>
        <td>No compatibility issues whatsoever, they can even be ran in parallel.</td>
    </tr>
    <tr>
        <td>PerWorldPlugins</td>
        <td>❓</td>
        <td>🔴</td>
        <td>Do not use PerWorldPlugins to manage Treasury! Treasury is a library plugin, there is zero point in managing it via PWP. In fact, you could potentially damage your server's economy by trying to disable it using PWP, because your plugins will suddenly not be able to access it. PWP is known to cause many issues, please run a Velocity/Waterfall/BungeeCord network instead if you need a multi-gamemode server network.</td>
    </tr>
    <tr>
        <td>PlugMan</td>
        <td>❓</td>
        <td>🟡</td>
        <td>We recommend that you don't use <code>/reload</code> or PlugMan, it causes problems with your server software and many plugins, possibly Treasury as well (although unlikely).</td>
    </tr>
</table>