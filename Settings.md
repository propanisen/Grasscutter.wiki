# Settings

All settings are in `config.json` next to the server jar. Restart the server after a change.

The settings most people want, all under `server.game` unless noted:

| I want to ... | Setting |
| --- | --- |
| multiply rewards, e.g. 8× | `gameOptions.rates.rewards` |
| multiply Battle Pass rewards | `gameOptions.rates.battlePassFree`, `battlePassPaid` |
| give everyone the paid Battle Pass | `gameOptions.battlePassPaidForAll` |
| get a new event banner every week | `gameOptions.bannerRotation` |
| change the welcome gifts | `joinOptions.welcomeMail`, `extraWelcomeMails` |
| hide icons in the Paimon menu | `server.dispatch.hiddenMenuIcons` |
| turn off account creation in the browser | `account.webRegistration` |

What each one does, with examples: [setup.md](https://github.com/propanisen/Grasscutter/blob/main/docs/setup.md#settings).
