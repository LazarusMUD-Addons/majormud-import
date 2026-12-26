# MajorMUD importer for LazarusMUD

An add-on for [LazarusMUD](https://github.com/LazarusMUD/LazarusMUD). It makes a world from the MajorMUD 1.11p files you own.
It contains no MajorMUD files; you supply your own copy.

Needs LazarusMUD v0.1.53 or newer. This repository holds the releases.

## Install

1. Download the `.lzaddon` file from the [Releases page](https://github.com/LazarusMUD-Addons/majormud-import/releases).
2. In your server's console, open **Server › Add-ons**.
3. Under **Install an Add-on**, pick the file, read what it may do, press **Install**, and confirm.
4. Turn on its **On** switch, then press **Restart Console**. The game keeps running.

The console checks that the file is signed with the LazarusMUD add-on key before it installs it.

## Your files

Keep them together in one folder (files in folders inside it are not read). Upper and lower case do not matter.

Required:

- `WCCMMUD.DLL`, version 1.11p
- `WCCMMHLP.MSG` and `WCCMAP01.ANS`
- `WCCMSG`, `WCCTEXT`, `WCCRACE`, `WCCCLASS`, `WCCSPELS`, `WCCITEMS`, `WCCKNMSR`, `WCCSHOPS`, `WCCMP001`, and `WCCACTS`,
  each as `.VIR` or `.DAT`. A `.VIR` is the unplayed original and is used when both are there. A `.DAT` carries what
  happened in play, such as items players left.

Optional:

- `WCCMMUD.MSG`: the lines shown when a player quits or is disconnected for being idle.
- `WCCTEXT.MSG`: the page and question about lawful characters, shown when a player makes a character.
  Without these two, players see LazarusMUD's own wording. You can add them to the world later with the importer.
- `WCCMMUD.ini`: the game does not read it. The importer tells you which of its settings to set again in **Game Options**.
- Other `.ANS` files are imported as maps.

## Make the world

1. In the console's menu, open **Add-ons › MajorMUD importer**.
2. Drop your folder on the page, or press **Choose a folder**.
3. Read **What was found**. The importer names any file that is missing or incomplete.
4. Type a name for the world and press **Make the world**. Your other worlds do not change.

## Make it live

**Every character starts fresh in the new world.** Accounts and server settings stay, and the players are backed up first.

1. Open **Game › Game Options**. On the **Worlds** card, press **Make Live…** beside your new world.
2. Set how many minutes of warning players get, press **Continue**, type the world's name, and press **Make Live**.
3. The game stays closed. To look inside first, open **Game › Live Ops › Close the Game**, add your account under
   **Accounts Allowed In**, press **Save Changes**, and sign in. Then press **Open the Game**. If you don't see that button,
   reload the page.

## Switch back

The world that was live stays on the **Worlds** card, renamed to "Live world until" and the date, and **Make Live…** puts it back. Characters start fresh again.

To bring back the characters you had before, make the old world live first. Then open **Server › Backups** and press
**Restore…** on the backup made when you made the MajorMUD world live. Two backups may show that same minute: press
**Details** on each and pick the one that has your characters. Everything players did after that backup is lost.

## Problems

Report them on the [LazarusMUD issues page](https://github.com/LazarusMUD/LazarusMUD/issues).

MajorMUD is copyrighted and trademarked by Elwynor Technologies. LazarusMUD is an independent project.
