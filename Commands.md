# Commands

Type commands into the chat of the game with `/` in front. In the server console, leave the `/`
out.

## For every player

| Command | What it does |
| --- | --- |
| `/gm help` | Lists everything you can do. |
| `/gm oculus status` | Shows collected and missing oculi. |
| `/gm oculus collect <region>` | Collects all oculi of a region. |
| `/gm oculus offer` | Offers your oculi to the statue of the region you are in. |

Regions: `mondstadt`, `liyue`, `dragonspine`, `inazuma`, `chasm`, `sumeru`, `fontaine`, `natlan`,
`nodkrai`, `snezhnaya`, `other`, or `all`.

## For admins

`@10001` at the end is the UID of the player the command is for.

| Command | What it does |
| --- | --- |
| `account create <name>` | Creates an account (console only). |
| `give 202 -n 1000 @10001` | Gives an item, here 1000 Mora. |
| `setprop wl 4 @10001` | Sets the World Level. |
| `battlepass paid on @10001` | Unlocks the paid Battle Pass. |
| `quest finish <step> @10001` | Finishes a stuck quest step. |
| `player list` | Shows who is online. |
| `help <command>` | Shows how a command is written. |

More: [setup.md](https://github.com/propanisen/Grasscutter/blob/main/docs/setup.md#commands).
