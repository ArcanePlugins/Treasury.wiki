# Page Information

<table>
    <tr>
        <th>Page Completion</th>
        <th>Valid as of</th>
        <th>Notes</th>
    </tr>
    <tr>
        <td>🟢 100%</td>
        <td>v1.2.0</td>
        <td>None</td>
    </tr>
</table>

# Treasury Placeholders

You can use the [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) plugin to make various values from the Treasury API display in holograms, chat messages, etc! :)

# List of all placeholders added:

## Economy API

### Top Balance

In order to enable the baltop placeholders, please see below:
> Treasury's PlaceholderAPI hook settings are in PlaceholderAPI's config.yml - enable baltop placeholders as shown below:
>
> ![PAPI config showcase](https://i.ibb.co/WnXpBqY/treasury.png)

These placeholders do not need a player object to function.

- `treasury_eco_top_balance`
- `treasury_eco_top_balance_{currency}`
- `treasury_eco_top_balance_fixed`
- `treasury_eco_top_balance_fixed_{currency}`
- `treasury_eco_top_balance_formatted`
- `treasury_eco_top_balance_formatted_{currency}`
- `treasury_eco_top_balance_formatted_{precision}dp`
- `treasury_eco_top_balance_commas`
- `treasury_eco_top_balance_commas_{currency}`

### Top Player
These placeholders do not need a player object to function.

- `treasury_eco_top_player`
- `treasury_eco_top_player_{currency}`
- `treasury_eco_top_player_{currency}_{position}`

### Balance
These placeholders need a player object to function.
- `treasury_eco_balance`
- `treasury_eco_balance_{currency}`
- `treasury_eco_balance_{precision}dp`
- `treasury_eco_balance_fixed`
- `treasury_eco_balance_fixed_{currency}`
- `treasury_eco_balance_commas`
- `treasury_eco_balance_commas_{currency}`
- `treasury_eco_balance_formatted`
- `treasury_eco_balance_formatted_{currency}`
- `treasury_eco_balance_formatted_{precision}dp`

### Top rank
These placeholders need a player object to function.
- `treasury_eco_top_rank`
- `treasury_eco_top_rank_{currency}`