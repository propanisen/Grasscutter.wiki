# Set up a server

**The easy way:** GCLauncher can install and start a server on your PC by itself, with everything
it needs. See
[local server](https://github.com/propanisen/GCLauncher/blob/main/docs/local-server.md).

**By hand**, for example on a home server:

1. Install **Java 21** and **MongoDB**, and start MongoDB.
2. Download `grasscutter-7.2.0-<n>.zip` from the [latest release](https://github.com/propanisen/Grasscutter/releases/latest) and unpack it.
3. Put the resource pack next to the jar:

   ```sh
   git clone --depth 1 https://github.com/propanisen/Grasscutter-Resource.git resources
   ```

4. Start the server once with `./start.sh` (Windows: `ServerStart.cmd`), then stop it with
   `stop`. It has now written `config.json`.
5. In `config.json`, set `server.http.accessAddress` and `server.game.accessAddress` to the
   server's address in your network, for example `192.168.1.30`.
6. Open the ports **TCP 8088** and **UDP 22101** in the firewall.
7. Start the server again and create an account at `http://<server>:8088/account`.

With the default address `127.0.0.1`, only the server machine itself can play.

## Updating

1. Stop the server.
2. Replace the jar with the one from the new release.
3. Update the resource pack: `git -C resources pull`.
4. Start the server. Accounts, progress and settings are kept.

The full guide, also for running it as a service: [setup.md](https://github.com/propanisen/Grasscutter/blob/main/docs/setup.md).
