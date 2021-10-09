# Warning
This page is temporary. It will receive a significant improvement once it is ready for release.

# List
* `/treasury`
  * Base command, does nothing on its own
  * Requires permission `treasury.command.treasury` (given to all users by default)
* `/treasury help`
  * Prints a list of available commands to the user
  * Requires permission `treasury.command.treasury.help` (given to all users by default)
* `/treasury info`
  * Prints a list of information about Treasury and whichever economy provider the server is using.
  * Requires permission `treasury.command.treasury.info` (given to all users by default)
* `/treasury migrate <providerFrom> <providerTo>`
  * Attempts to migrate all account data from one economy provider to another.
  * Requires permission `treasury.command.treasury.migrate` (given to operators only by default)