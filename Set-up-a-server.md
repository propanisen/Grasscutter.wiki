# Set up a server

**The easy way:** GCLauncher can install and start a server on your PC by itself, with everything
it needs. See
[local server](https://github.com/propanisen/GCLauncher/blob/main/docs/local-server.md).

**By hand**, for example on a home server:

1. Install **Java 21** and **MongoDB**, and start MongoDB.
2. Download `grasscutter-7.3.0-<n>.zip` from the [latest release](https://github.com/propanisen/Grasscutter/releases/latest) and unpack it.
3. Put the resource pack next to the jar:

   ```sh
   git clone --depth 1 https://github.com/propanisen/Grasscutter-Resource.git resources
   ```

4. Start the server once with `./ServerStart.sh` (Windows: `ServerStart.cmd`), then stop it with
   `stop`. It has now written `config.json`.
5. In `config.json`, set `server.http.accessAddress` and `server.game.accessAddress` to the
   server's address in your network, for example `192.168.1.30`.
6. Open the ports **TCP 8088** and **UDP 22101** in the firewall.
7. Start the server again and create an account at `http://<server>:8088/account`.

With the default address `127.0.0.1`, only the server machine itself can play.

## Updating

1. Stop the server.
2. Run `./ServerUpdate.sh` (Windows: `ServerUpdate.cmd`) in the server folder. It updates the
   server and a resource pack cloned with git.
3. Start the server. Accounts, progress and settings are kept.

The server and the resource pack belong together: since v7.3.0-13 the spawns, chests and drops come
from the pack. Replace a pack from a zip by hand at every update. Coming from v7.3.0-7 or older, get
the update script first:
[Updating](https://github.com/propanisen/Grasscutter/blob/main/docs/setup.md#updating).

## Moving from 7.2.0 to 7.3.0

Your accounts and story progress carry over: the database of a 7.2.0 server works with 7.3.0.

1. Tell your players: after the move, only the 7.3.0 game can connect.
2. Stop the server and back up the database: `mongodump --db grasscutter --out backup-7.2.0`.
   Keep a copy of the server folder too.
3. From the new zip, copy `grasscutter-7.3.0.jar`, `ServerStart.sh` and `ServerStart.cmd` into the
   server folder. Keep `config.json`, `resources/` and the database.
4. Update the resource pack (`git -C resources pull`) and start the server.

Step by step, with going back:
[Moving to a new game version](https://github.com/propanisen/Grasscutter/blob/main/docs/setup.md#moving-to-a-new-game-version-720--730).

The full guide, also for running it as a service: [setup.md](https://github.com/propanisen/Grasscutter/blob/main/docs/setup.md).
