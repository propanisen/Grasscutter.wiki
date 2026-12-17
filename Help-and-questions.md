# Help and questions

## Login and connection

**The launcher shows the server as offline.**
Check the address, that the server runs, and that TCP 8088 and UDP 22101 are open.

**Login works on the server machine only.**
`accessAddress` in `config.json` is still `127.0.0.1`.
See [Set up a server](Set-up-a-server), step 5.

**I forgot my password.**
The account page can change a password you know. A forgotten one can only be reset by the owner of
the server.

**The first login takes very long.**
Normal on a new server. It prepares the world once; later logins are faster.

## Playing

**A quest is stuck.**
1. Log out and in again.
2. Look at the known problems on the [Story](Story) page.
3. An admin can finish the step with `quest finish <step> @<uid>`.
4. Open an [issue](https://github.com/propanisen/Grasscutter/issues) with the quest name and the step it shows.

**The chat says that a quest step was skipped.**
That part needs scripts that only exist on the official servers. The story goes on without it.

**I cannot enter a domain.**
Same reason. All of them are in [Quests and domains that cannot work](Unplayable-quests).

**The quest log is empty.**
An old `config.json` may have quests turned off, see [setup.md](https://github.com/propanisen/Grasscutter/blob/main/docs/setup.md#quests).

## General

**Can I use my official account?**
No. Never enter its login here. Accounts of this server are separate.

**Does it work with another game version?**
No, only with 7.3.0. Keep a copy of your game folder (and on Android the XAPK and the game data): the official launcher updates the game, and a newer game cannot connect. Only every second or third game version is followed.

**Something else is broken.**
Open an [issue](https://github.com/propanisen/Grasscutter/issues) and say what you did and what you saw.
