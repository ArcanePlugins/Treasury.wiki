# Page Information

<table>
    <tr>
        <th>Page Completion</th>
        <th>Valid as of</th>
        <th>Notes</th>
    </tr>
    <tr>
        <td>❓ ??%</td>
        <td>Pre-release</td>
        <td>This page is work-in-progress.</td>
    </tr>
</table>

# About

Treasury contains an Economy API which facilitates the interaction between Economy Providers and Consumers. For example, a shop plugin can request the balance of a player, and withdraw from their balance.

Here is a diagram which might help illustrate how plugins use Treasury's Economy API:

![Example Economy API Diagram](https://i.ibb.co/5vSJswf/Treasury-Economy-API-Example-Diagram.png)

# Accounts

This API is built on the foundation that there are Player and Non-Player accounts.

## Player Accounts
Player Accounts are owned by individual players. Treasury does not pose any limits for players to manage their own balances.

## Non-Player Accounts
Non-Player Accounts, however, are not owned by any single user. Instead, these accounts can have any amount of *members*, which are individual players with their own set of account management permissions which control their access to interacting with the non-player account.