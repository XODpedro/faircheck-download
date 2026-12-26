<div align="center">

<img src="docs/icon.png" width="96" alt="Fair Check icon">

# Fair Check

**A PC check for game servers that shows its work.**<br>
It reads the records Windows already keeps, lists what ran and what was erased, and explains each finding in plain English.

[Download](https://github.com/XODpedro/faircheck-download/releases/latest) · [For players](#for-players) · [For checkers](#for-checkers) · [Privacy](#privacy)

</div>

---

![Findings](docs/findings.png)

<sub>All pictures use demo data.</sub>

## For players

1. Download `FairCheck-…-portable.exe` from the [latest release](https://github.com/XODpedro/faircheck-download/releases/latest). There is nothing to install.
2. Open it and type the PIN that the checker sent you. You see who is asking and what will be looked at.
3. If you agree, tick the box, press **Check** and say yes to the Windows prompt. It takes about a minute.

You see the same report the checker sees. You can say no at any point before it starts, and nothing is sent.

The app is not signed with a paid certificate, so Windows may say that it protected your PC. Press **More info**, then **Run anyway**. Each release lists the SHA-256 of the file, so you can compare it first.

![PIN screen](docs/app-pin.png)

## For checkers

Checkers work in a web panel, by invitation from the team that runs it.

<table>
<tr>
<td width="50%"><img src="docs/panel-scans.png" alt="Creating a PIN in the panel"></td>
<td width="50%"><img src="docs/panel-report.png" alt="A report in the panel"></td>
</tr>
<tr>
<td align="center"><sub>Create a PIN and follow the check live</sub></td>
<td align="center"><sub>Read the report, decide and leave notes for the team</sub></td>
</tr>
</table>

- **Discord bot**: posts each result in the channel you choose, with buttons to open the report and decide. `/pin` creates a PIN and can send it to the player.
- **Screen viewing**: the player is asked every time, a bar stays on top while it is on, and either side can stop it. View only.
- **Team rules**: your own file names, exact files, or text inside files.
- **Encrypted reports**: a report is encrypted on the player's PC and opened in the checker's browser. The server cannot read it.

![Discord page](docs/discord.png)

## What it looks at

| Area | Where it comes from |
| --- | --- |
| Programs that ran, even if deleted | Prefetch, BAM, SRUM, Amcache, PCA, UserAssist, ShimCache, crash records |
| Deleted and renamed files | NTFS change journal, Recycle Bin |
| Folders and files that were opened | File Explorer history, recent files, and program and zip files in Downloads, Desktop and Documents |
| Erased or disabled records | Gaps in event logs, journal age, emptied lists, recording services that are off |
| Commands and scripts | PowerShell history and log, Run box. Only the ones that download, hide code or erase traces |
| Drivers and devices | Known vulnerable drivers, FPGA cards, programmable boards acting as a mouse, USB storage |
| Things that start by themselves | Tasks, services, startup, replaced Windows parts |
| Open programs | Windows hidden from screen capture, overlays, foreign libraries inside Windows programs |
| Games | FiveM, GTA V, Minecraft, Roblox, Counter-Strike, Rust, Rainbow Six, Call of Duty, Fortnite and DayZ. Minecraft mods are read from the inside, so a renamed file is still recognised |
| Cheat sites | Only when the checker asks for it. The player is told before agreeing |

![Timeline](docs/timeline.png)

## Results

- **Detection**: a name or detection that rarely has an innocent explanation.
- **Warning**: has normal explanations too, listed next to it. Ask about it.
- **Info**: context only.

Fair Check never says that someone is a cheater, and never says that a PC is proven clean. A person decides.

## Privacy

- Asks first, and only reads. It changes nothing on the PC.
- Does not open messages, passwords, photos or documents, and never reads account tokens.
- Names of folders and files you opened are only kept if they match a known cheat or a team rule. The report does list the programs that ran.
- The Windows user name is hidden in every path.
- Without a PIN nothing is sent. With one, the encrypted report goes to the team named on screen. If that team shows results on Discord, a short result goes there too, and the screen says so.
- Reports that nobody saves are erased after 24 hours.

## Limits

- It does not read the memory of running games, so it can miss cheats that never touch the disk.
- A renamed cheat that nobody has listed shows up only as an unsigned program.
- Windows 10 and 11 only.

## About this repository

This page is for downloads. The app is free to use, and its source code is not public for now.

The driver lists come from the [LOLDrivers](https://github.com/magicsword-io/LOLDrivers) project (Apache License 2.0).

Made by [XODpedro](https://github.com/XODpedro).
