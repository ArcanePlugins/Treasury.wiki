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
        <td>This page is work-in-progress.</td>
    </tr>
</table>

# About

Treasury contains an Economy API which facilitates the interaction between Economy Providers and Consumers. For example, a shop plugin can request the balance of a player, and withdraw from their balance.

Here is a diagram which might help illustrate how plugins use Treasury's Economy API:

![Example Economy API Diagram](https://i.ibb.co/5vSJswf/Treasury-Economy-API-Example-Diagram.png)

# Accounts

The Economy API offers Player and Non-Player accounts.

## Player Accounts
Player Accounts are owned by individual players. Treasury does not pose any limits for players to manage their own balances.

## Non-Player Accounts
Non-Player Accounts, however, are not owned by any single user. Instead, these accounts can have any amount of *members*, which are individual players with their own set of account management permissions which control their access to interacting with the non-player account. Non-Player accounts can also serve as bank accounts through using the Account Members and Account Permissions systems, built-in. Treasury does not limit any transactions, it is up to the economy provider to ensure a player has permission to modify a non-player account (if such feature is available in the provider). We've made this extremely easy to check.