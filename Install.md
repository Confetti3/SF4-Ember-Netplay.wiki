![Install](images/banner-Install.svg)

<details>
<summary><b>On this page</b></summary>

- [Which download do I need?](#which-download-do-i-need)
- [Get started](#get-started)
- [What's inside](#whats-inside)
- [Settings and updates](#settings-and-updates)

</details>

## Which download do I need?

The [release page](https://github.com/Confetti3/SF4-Ember-Netplay/releases/latest) lists six files. Most people need only one of them:

| You are | Download | Then |
| --- | --- | --- |
| **New to Ember, on Windows** | [`sf4-ember-netplay-1.7.4-setup.exe`](https://github.com/Confetti3/SF4-Ember-Netplay/releases/download/v1.7.4/sf4-ember-netplay-1.7.4-setup.exe) | Install into a new, empty folder. It adds a Start menu entry and an uninstaller. |
| New, and you'd rather not run an installer | [`sf4-ember-netplay-1.7.4.zip`](https://github.com/Confetti3/SF4-Ember-Netplay/releases/download/v1.7.4/sf4-ember-netplay-1.7.4.zip) | Extract everything into a new, writable folder. |
| **Already on Ember 1.7.0 through 1.7.3** | Nothing | Start Ember. It offers the update at launch and keeps your settings, recordings and replays. |
| On an Ember older than 1.7.0 | The setup.exe above | Run it over your Ember folder. It updates the folder in place. |
| **On a Steam Deck or Linux** | See the guide | [Steam Deck guide](Steam-Deck) or [Linux guide](Linux). Ember runs through Proton. |
| On the old SF4 Netplay Launcher | The setup.exe or zip above | Moving to Ember is a fresh install. Keep the old launcher in its own folder. |

You don't need the other files:

- **`upgrade-…-1.7.3-to-1.7.4.zip`** is what Ember's own updater downloads. You never need to open it yourself.
- **`.sha256` files** are checksums, for checking a download.
- **Source code (zip / tar.gz)**, which GitHub adds to every release, is the code. It is not something you can play.

**Everyone in a room needs the same Ember version, spectators included.** 1.7.3 and 1.7.4 cannot share a room. If a friend can't join you, check that you both show 1.7.4 under **Settings > System > Updates**.

### Stable and Nightly

This repository publishes **Stable** releases, the ones linked above. **Nightly** builds, with the newest features before they're finished, come from the separate [Nightly repository](https://github.com/Confetti3/SF4-Ember-Netplay-Nightly/releases). Nightly players can only play rooms with other Nightly players. To switch, choose **Update channel** under **Settings > System > Updates** in Ember. Stable is the right choice unless you want to test new features.

## Get started

You need **Windows 10 or later (x64)** and your own **Steam copy of Ultra Street Fighter IV**. The game is not included. You also need the latest **Microsoft Visual C++ x86 runtime**: Ember offers the download if yours is missing or too old.

1. Install Ember as shown in [Which download do I need?](#which-download-do-i-need)
2. Start **Ember** from the Start menu, or run `Launcher.exe` from the folder. The game starts with Ember in it. If Ember can't find the game, it asks for the folder with `SSFIV.exe`.
3. The first time, Ember asks whether to read its menus aloud, which language to use and which controller you'll play with. You can skip this and change it later in **Settings**.
4. Press **F10**, or **Start** at the game's main menu, to open Ember. Go to **Online play**:
   - **Public rooms** lists open rooms. **Quick join** finds a free seat for you.
   - **Create room** makes a private room. Copy its invitation or short link and send it to your friends.
   - **Join room** takes an invitation a friend sent you. A short link opens Ember and joins from your browser.
5. In the room, sit at a free seat, join a table's queue or watch. Choose your fighter, then press **Ready**.

You don't need an account, a VPS or any port forwarding. When two players can't connect directly, Ember goes through a relay. Discord is optional, for invitations and your Discord status. If Windows Defender stops the download, see [Windows Defender](Windows-Defender).

You'll find public rooms, rankings and shared replays on the website too: [embernetplay.link/rooms](https://embernetplay.link/rooms), [embernetplay.link/rankings](https://embernetplay.link/rankings) and the [replay archive](https://archive.embernetplay.link/).

## What's inside

| Play together | Make it yours |
| --- | --- |
| Private rooms for up to 16 people, with 1 to 8 tables | Fighter, edition, costume, color and Ultra on one board |
| Public rooms, Quick join, rankings and classes (D to Grand Master) | Player card with your main, flag, title and record |
| Arcade and King of the hill rooms with cabinets | Pads, arcade sticks, keyboard and mouse |
| Sets from first to 1 up to first to 10, and instant rematch | Menus read aloud, TV mode and 14 languages |
| Spectating, room chat and short links | Training with a frame meter, dummy recording and replies |
| Tournaments with Ember ID | A replay library, video export and a public replay archive |

### A room for the whole group

![A King of the hill room with sixteen cabinets, the members list and chat, using made-up sample players](images/ember-king-of-the-hill.png)

Sit at a table, join its queue or watch the next game. The room host sets the rules for each table, such as rounds, time and set length. After a game, both players can choose to rematch at once without going back to the room. In **Arcade** and **King of the hill** rooms, players sit at cabinets and the winner stays on.

### Choose your fighter

![Ember's fighter select, with the roster and the chosen fighter's costume, color and Ultra](images/ember-fighter-selection.png)

Pick your fighter, edition, costume, color and Ultra on one board, before you join a room or while you wait. Costume previews show each outfit and color before you choose it.

### Frame meter

![Ember's frame meter during a Juri versus Hakan training session](images/ember-frame-meter.png)

**Play offline > Training** opens on its own select for your fighter, the dummy and the stage. Inside Training you get a frame meter, frame data, hitboxes, dummy recording and dummy replies. See the [Training lab guide](Training-Lab).

The menu pictures above are drawn by Ember's own interface code with made-up sample players. The frame meter picture is from a real game.

### Controls

| Action | Keyboard | Xbox-style pad | DirectInput arcade stick |
| --- | --- | --- | --- |
| Open Ember | F10 | Start (at the game's main menu) | Start |
| Move | Arrow keys | D-pad | Stick |
| Select | Enter | A | Light kick |
| Back | Escape | B | Medium kick |
| Previous / next tab | Page Up / Page Down | LB / RB | Light punch / Heavy punch |
| Change fighter (in a room) | F | X | |
| Table options (in a room) | T | Y | |
| Chat (in a room) | C | View | |

The right mouse button also goes back. You can choose other menu buttons for a stick on its **Button layout** screen. Back from Home hides Ember and keeps you in your room. To leave a room, use **Leave room**. More detail is in the [controller guide](Controllers-and-Menus).

## Settings and updates

Ember keeps your settings in `%APPDATA%\sf4e`, so they stay through updates. **Settings > System > Updates** shows your version and has **Check for updates** and the update channel; **Support** beside it exports diagnostics, and **Help & about** holds the attribution. Each update is checked against its SHA-256 before it installs.

**`release` is Ember's current branch.** [Legacy `main`](https://github.com/Confetti3/SF4-Ember-Netplay/tree/c6f2f1907f396c40a8542cc056e3bafa2adb3bde) keeps the old SF4 Netplay Launcher, with its [archived README](https://github.com/Confetti3/SF4-Ember-Netplay-Nightly/blob/nightly/docs/archive/README-pre-ember.md). The [branch archive](https://github.com/Confetti3/SF4-Ember-Netplay-Nightly/blob/nightly/docs/archive/README.md) keeps retired development branches as tagged snapshots.

---

[Home](Home) | [Next: Steam Deck](Steam-Deck)
