# FAQ

Quick answers to the questions players ask most.

**Installing and updating**

- [What do I need?](#what-do-i-need)
- [Why does the first install take so long?](#why-does-the-first-install-take-so-long)
- [Windows SmartScreen warned me about the launcher. Is it safe?](#windows-smartscreen-warned-me-about-the-launcher-is-it-safe)
- [The install stopped part way. What now?](#the-install-stopped-part-way-what-now)
- [How do I update?](#how-do-i-update)
- [Steam updated the game. What do I do?](#steam-updated-the-game-what-do-i-do)
- [I can't sign in: Big Ant's servers are down](#i-cant-sign-in-big-ants-servers-are-down)
- [How do I go back to the stock game?](#how-do-i-go-back-to-the-stock-game)

**Saves**

- [Are my saves safe?](#are-my-saves-safe)
- [Will my old careers still work?](#will-my-old-careers-still-work)
- [How do I restore a backup?](#how-do-i-restore-a-backup)

**Playing**

- [Can I play online?](#can-i-play-online)
- [Where are the Revamp's settings?](#where-are-the-revamps-settings)
- [How do I skip the intro?](#how-do-i-skip-the-intro)
- [How do I get PlayStation button prompts?](#how-do-i-get-playstation-button-prompts)
- [The game feels too hard (or too easy) since installing. Why?](#the-game-feels-too-hard-or-too-easy-since-installing-why)
- [What's the bar on the right of my player's card?](#whats-the-bar-on-the-right-of-my-players-card)
- [I'm streaming. Is the music safe?](#im-streaming-is-the-music-safe)

**Other mods and games**

- [Can I use Blobset Tools mods with the Revamp?](#can-i-use-blobset-tools-mods-with-the-revamp)
- [What's the Rugby 25 Expansion?](#whats-the-rugby-25-expansion)
- [Do I need Rugby League Live 4 for the old kits?](#do-i-need-rugby-league-live-4-for-the-old-kits)

**Problems**

- [How do I report a bug?](#how-do-i-report-a-bug)
- [The game crashed. Where are the crash reports?](#the-game-crashed-where-are-the-crash-reports)

---

## Installing and updating

### What do I need?

- Rugby League 26 on Steam (PC), fully updated
- Windows 10 or 11
- About 12 GB of free disk space
- About 30 minutes for the first install

Download **RL26-Revamp-Launcher.exe** from the
[latest release](https://github.com/galaxsistudios/rl26-revamp-releases/releases/latest), run it and click **Install**.

### Why does the first install take so long?

The Revamp is **built on your PC from your own copy of the game**, so no game files are handed around. The launcher
downloads about 1.5 GB, then rebuilds textures, kits, crowds, coaches and menus from your game files. A first install
takes about half an hour (since release 0.0.21; it was nearly an hour and a half before 0.0.20), a bit longer on PCs with fewer CPU cores. Updates are
much quicker: usually a few minutes. A full reinstall after the first one (Repair, or the update after a Steam game
update) takes about 11 minutes, because the Revamp keeps what it already built.

### Windows SmartScreen warned me about the launcher. Is it safe?

SmartScreen warns about any new program that few people have downloaded yet. Choose **More info**, then **Run
anyway**. If Windows **Controlled folder access** is on, allow the launcher through it as well, or it can't write to
the game folder.

### The install stopped part way. What now?

Open the launcher again. It offers **Resume install**, which carries on from where it stopped. If a newer release is
out, take the update first, then resume. If it keeps stopping at the same place, send a [bug report](#how-do-i-report-a-bug).

If every install stops straight away with **"index has ... entries, registry expects ..."**, Steam has put the game's
files back while the Revamp still remembers an earlier install. Close the game and the launcher, run Steam's
**Verify integrity of game files** for Rugby League 26, then open the Revamp's `_backup` folder (`%LOCALAPPDATA%\RL26Revamp\_backup`,
or `_backup` in the folder you moved the Revamp to) and delete `added_entries.json`, `added_entries.base.data-0.blobset.pc.bak`
and every file whose name starts with `entry_`. Leave the folders and other files there. Then install again.

### My C: drive is full. Can the Revamp go on another drive?

Yes. The Revamp keeps its own files on C: even when the game is on another drive. In the launcher (version 0.0.16 or
newer), use the **Revamp Files** card to move them to another drive. If an install stops with "No space left on
device", that's the fix. Choosing C: again moves them back.

### How do I update?

Open the launcher. When a new release is out it offers an **Update**: it downloads only the changed files, re-runs
the steps they affect and backs up your saves first. The launcher from release 0.1.2 checks for new releases
while it's open and tells you when one is out. Older launchers only check when they open, so reopen yours to see a new
one, or download the newest launcher from the
[latest release](https://github.com/galaxsistudios/rl26-revamp-releases/releases/latest).

### Steam updated the game. What do I do?

A game update can replace files the Revamp changed. The launcher warns you when the game has been updated since the
release was built. Since release 0.0.12 the launcher can also hold game updates: it sets Steam to update Rugby League
26 only when you launch it, and warns you before **Play** when an update is waiting. Turn it on or off in the
launcher's settings (it closes and reopens Steam to change it). You need the 0.0.12 launcher from the
[latest release](https://github.com/galaxsistudios/rl26-revamp-releases/releases/latest) for this. Wait for a Revamp release that supports the new game version, then update through the launcher.

That update is a full reinstall. Keep **Steam running**: the Revamp first asks Steam to **Verify integrity of game
files**, which puts the game back to the new version's files. Then it sets aside its backup of the old version and
installs over the new files. Your saves are backed up first. Each Revamp release keeps Big Ant's changes from the game
update alongside its own.

Release 0.0.14 supports Rugby League 26 version 1.0.6004 (19 November 2026).

### The update is downloading stadiums. Is that normal?

Yes. The new stadiums are a separate download of about 2.4 GB (in two parts) that happens during the install or update. You only need it once, until the stadiums change. If your connection drops, run the update again and it picks
up where it stopped.

### I can't sign in: Big Ant's servers are down

The game needs to sign in to Big Ant's servers, the same as without the Revamp, so you'll have to wait until they're
back. The Revamp's old **Offline mode** has been removed because matches don't work properly without signing in: the
screen can turn bright white, the controls can stop, or the game can close.

It was removed in release 0.0.14. On an older release, untick **Offline mode** in the launcher and restart the game.

### Where did the MCG, Marvel Stadium and the Gabba go?

They were removed in release 0.0.14 and are back from release 0.0.15, in the stadium download the launcher fetches
during the update.

### How do I go back to the stock game?

Click **Revert to vanilla** in the launcher. It undoes every change and puts the game back exactly as it was, after
backing up your saves. You can install the Revamp again later.

## Saves

### Are my saves safe?

Yes. Before every install, update and revert, the launcher copies your whole `Saved Games\Rugby League 26` folder:
careers, competitions, your Academy players, clubs and kits, and your settings. The newest 10 automatic backups are
kept. **Saves & Academy > Back up now** makes one whenever you like, and those are kept until you delete them.

### Will my old careers still work?

Revamp careers and competitions save **separately** from stock ones. While the Revamp is installed you'll only see
Revamp saves, and stock saves come back when you revert. Nothing is moved or deleted.

You can keep **30 careers and 30 competitions** with the Revamp (the stock game keeps 10). The game warns you at 25,
and when you're full it tells you before you start a new one: delete an old save to make room.

The new career features need a **new career**. When a Revamp update changes the career save format, loading an older
career shows a warning that lists what changed. Starting a new career is the safe choice.

### How do I restore a backup?

In the launcher, open **Saves & Academy > Restore...**, pick a backup, then choose:

- **Everything:** careers, competitions, the Academy and settings; or
- **Only the Academy:** your custom and edited players, clubs and kits (careers stay as they are).

Your current saves are backed up first, so a restore can be undone. If Steam Cloud is on, Steam may offer its own
copy next time you play: choose the **local** files to keep the restore.

## Playing

### Can I play online?

No. Online play is switched off in the Revamp. A modded game behaves differently from everyone else's, and playing
online with mods risks your account. You can still browse and download Academy content. Before you upload anything,
the Revamp warns you that it may contain kits, logos or players other people don't have.

To play online, use **Revert to vanilla** first.

### Where are the Revamp's settings?

| What | Where |
|---|---|
| Gameplay (discipline, kicking, passing, AI, referees, HIAs, scrums...) | **Academy > Custom Difficulties**: edit a custom difficulty, then pick a category on the left (19 of them) |
| Graphics and Revamp Lighting | **Settings > Graphics** |
| Music, team songs and menu playlists | **Settings > Audio > Manage Music** |
| Match options (referees, kick-off, ball, markings, crowd) | **Play Now > Match Settings** |
| Training drills | **Play > Training Mode** |
| Quick play-the-ball buttons and player switching | **Settings > Control Settings** and **Settings > Player Switching** (also in the pause menu) |
| Button icons and skipping the intro | The launcher's settings |
| Live animations, coaches' box, training gains, lighting and more | The launcher: **Settings > Game settings...** (with the game closed) |

Custom difficulty settings only apply when you **play on that custom difficulty**. The preset difficulties use the
Revamp defaults. See [Turning it up, down or off](discipline-system.md#turning-it-up-down-or-off).

### How do I skip the intro?

Tick **Skip the boot splash screens** in the launcher and click **Apply settings**. You can also press Accept during
the intro to skip it.

### How do I get PlayStation button prompts?

Plug your PlayStation controller in **before** you press Play and the Revamp shows PS5 or PS4 prompts automatically.
To force a style (Xbox, PS4, PS5 or Switch), pick it in the launcher's settings and click **Apply settings**. If you
swap controllers, restart the game.

### The game feels too hard (or too easy) since installing. Why?

The Revamp changes a lot on the field: the CPU kicks better and uses its bench, passes can go wrong, and the
[discipline meter](discipline-system.md) makes tired, pressured teams crack. On harder difficulties your team's
discipline drains faster and the CPU stays calmer.

Make a custom difficulty (**Academy > Custom Difficulties**) to tune it: for example, lower **Discipline Strength**,
**Passing Errors** or **Kick Skill Effect**, or switch **Discipline** off.

### What's the bar on the right of my player's card?

That's the player's **discipline**. Blue is settled, red means they're close to giving away penalties or getting binned. See
[The Discipline System](discipline-system.md).

### I'm streaming. Is the music safe?

The menu music defaults to the **Non-Copyrighted (Stream Safe)** playlist. The **Copyrighted** playlist and the club
run-out, winning and try songs are real songs. Switch off any you don't want in **Settings > Audio > Manage Music**.

## Other mods and games

### Can I use Blobset Tools mods with the Revamp?

Yes, but only in Blobset Tools' **Mod Loader mode**. Don't use its other modes with the Revamp installed.

### What's the Rugby 25 Expansion?

An optional add-on for players who also own **Rugby 25** on Steam. It adds Rugby 25's tackles, celebrations, tunnel
walks and referee moments, converted on your PC from your own copy. Only a Steam copy works, and Steam must be running
and signed in to the account that owns it. The launcher shows **Add the expansion** when
Rugby 25 is installed, and **Remove** takes it out again. See
[What the Revamp Changes](whats-changed.md#the-optional-rugby-25-expansion).

### Do I need Rugby League Live 4 for the old kits?

No. Since release 0.0.20 the older kits (2017 to 2024) and the balls from the older Rugby League games are free
optional packs, so the main download is smaller. Get the ones you want from
[rl26-revamp-mods](https://github.com/galaxsistudios/rl26-revamp-mods) (or the Discord's mod-releases channel), then
in the launcher click **Mods...**, add the zip, tick it and click **Apply**. The kits appear in each club's
**KIT LIBRARY** (Academy club > Uniforms) and the balls in the Match Ball list.

### Where did the older kits and balls go?

See [the question above](#do-i-need-rugby-league-live-4-for-the-old-kits): they're optional packs since release
0.0.20. Your saves still load without them. A kit copied from a pack kit shows plain grey and a pack ball falls back to
the standard ball until you add the pack.

## Problems

### How do I report a bug?

1. Go to **Settings > Graphics > Revamp Diagnostics** and set **Debug Logging** to **On**.
2. Make the problem happen again, then quit the game.
3. In the launcher, click **Bug report**. It saves a zip of your logs to your **Desktop**, with your Windows user name
   removed.
4. Send the zip along with what you did and what went wrong.

Turn Debug Logging back **Off** afterwards. It writes a lot of files.

### The launcher says the game started without the Revamp's loader

The Revamp's loader (`xinput9_1_0.dll` in the game folder) didn't run, so the game started with none of the Revamp's
game patches, and the Revamp's data can crash it. The usual cause is Windows 11's **Smart App Control**, which blocks
the loader. Turn it off in **Windows Security > App & browser control > Smart App Control settings > Off**, then
start the game again. (On some Windows versions it can't be turned back on without resetting Windows.)

If Smart App Control is already off, check overlay tools (MSI Center and similar), **Windows Security > Exploit
protection > Program settings** for `rugbyleague1.exe`, and your antivirus history. The **Bug report** zip says what
it found. The warning needs the launcher from release 0.0.20 or later.

### The game crashed. Where are the crash reports?

In the `revamp_crashes` folder inside the game folder, or in `%LOCALAPPDATA%\CrashDumps` if Windows is set to keep
crash dumps. You don't need to dig them out: since release 0.0.12 the **Bug report** button includes the newest ones
from either place. If you made a bug report with an older version, send the `.revamp.txt` file from that folder
too.

[Back to the info index](README.md)
