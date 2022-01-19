# Page Information

<table>
    <tr>
        <th>Page Completion</th>
        <th>Valid as of</th>
        <th>Notes</th>
    </tr>
    <tr>
        <td>❓ ??%</td>
        <td>v1.0.0</td>
        <td>None</td>
    </tr>
</table>

# Notes

## Applying Changes

Whenever you have finished making your changes to this configuration file, save it. If your server is already running, then execute `/treasury reload`. This will make the changed settings now apply, without you needing to restart your server. :)

# File Documentation

## Debugging

### `debug`

The debug logger is a system in Treasury only accessible
to server administrators by default. It is used by Treasury
developers on their test servers to assist in diagnosing any
issues that may be present. It is recommended that all server
owners leave this area alone as it will send a lot of spam to
your console. Developers can configure what categories of debug
logs they want to see to filter out all the messages.

### `debug.enabled-categories`

What debug-categories should be sent to the console? This setting allows you to tune what categories of debug messages will be sent to the server's console. The list functions as a blacklist or whitelist, as set by the `mode`.

### `debug.enabled-categories.mode`
What list mode should the debug logger use?

* `WHITELIST` - only the specified categories in the list will be enabled.
* `BLACKLIST` - only the non-specified categories in the list will be enabled.

> Type: `String` (`DebugCategoryMode` constants)

> Default: `WHITELIST`

Contents of the debug logger categories list.
Add entries to the whitelist/blacklist here.
Use debug categories from the `DebugCategory` enum, available at GitHub.

> Type: `List<String>` (`DebugCategory` constants)

> Default: `[]` (empty)

## Update Checking

### `update-checker`

It is recommended you leave this enabled.
The update checker makes a single check to the SpigotMC
website to see if you are running the latest version of
Treasury. It is asynchronous, and only sends a message
if there is a new version available.

### `update-checker.enabled`

Should the update checker be enabled? This setting allows you to enable/disable the update checker.

> Type: Boolean

> Default: `true`