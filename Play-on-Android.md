# Play on Android

The phone needs no root. You build the app once on a PC and then install it on the phone.

You need:
- a PC with Java 17 or newer, and `adb`,
- the official app in version **7.3.0** as an XAPK file,
- a Grasscutter 7.3.0 server.

In short:
1. Download [Grasscutter-Android](https://github.com/propanisen/Grasscutter-Android).
2. Put the XAPK into its `apk` folder.
3. Run `java Build.java`.
4. Install the result on the phone.
5. Start the app, enter your server and tap **Start game**.

Every step is explained in the
[Grasscutter-Android README](https://github.com/propanisen/Grasscutter-Android#readme).

**Good to know:**
- After the first login the game downloads its data, up to about 78 GB. The server can provide it,
  see [download mirror](https://github.com/propanisen/Grasscutter/blob/main/docs/setup.md#android-download-mirror).
- Keep the `keystore` folder. Without it, updates cannot be installed over the app.
- The server cannot check passwords of Android logins yet. Anyone who knows an account name can
  sign in with it, so only let people you trust reach your server.
