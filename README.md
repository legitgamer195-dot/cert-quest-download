# Cert Quest

Run a small PC repair shop and practice the hands-on side of CompTIA A+, Network+ and Security+. Free, for Windows, and made with high school students in mind.

**[Download CertQuest.exe](https://github.com/legitgamer195-dot/cert-quest-download/releases/latest/download/CertQuest.exe)** (about 195 MB)

![Your repair shop](screenshots/shop.png)

## What you do

- **A+:** build PCs from a parts catalog, and repair ones that beep, overheat or die in the middle of a stream.
- **Network+:** visit a school, question people, run commands and fix the real cause, step by step.
- **Security+:** work through a pretend, authorized pentest, and help a friend whose account got phished.
- **The QuietMoth case:** collect clues, name the hacker and defend a bakery against a live attack.
- **Your own style:** make your own tech, and build a dream setup with RGB lights and a photo mode.
- **Challenges:** speed runs, a daily challenge and score cards to share.

| | |
| --- | --- |
| ![Repairing a PC](screenshots/pc_repair.png) | ![Finding out why a PC lags](screenshots/network.png) |
| ![Taking back a stolen account](screenshots/security.png) | ![Defending the bakery](screenshots/bakery.png) |

![The dream setup](screenshots/dream_setup.png)

## Download and play

1. Click the download link above, or open [Releases](https://github.com/legitgamer195-dot/cert-quest-download/releases) and pick `CertQuest.exe`.
2. Double-click the file. There is nothing to install.
3. Make your character. Then Dee walks you through a first repair, which takes about four minutes.

You need 64-bit Windows and a graphics card that supports Vulkan or DirectX 12.

**Windows may show a warning.** The game isn't signed with a paid certificate, so Windows may say that it protected your PC from an unrecognized app. That message means Windows doesn't know who made the file. Leave your antivirus on, only use the file from this page, and compare its checksum first if you want to be sure:

```powershell
Get-FileHash .\CertQuest.exe
```

The result should match the SHA-256 on the [release page](https://github.com/legitgamer195-dot/cert-quest-download/releases/latest). If it matches and you want to play, choose **More info**, then **Run anyway**. On a school computer, ask the person who runs it first.

## Controls

| Where | Keys |
| --- | --- |
| Shop | `W A S D` to walk, mouse to look, `E` or click to use something |
| Jobs | Click things, drag to look around, scroll to zoom. Type commands, or click the ones shown |
| Anywhere | `Esc` for the pause menu: sound, graphics, photo mode, restart, quit |

- **Is it slow?** Set Graphics quality to **Low** in `Esc` > Settings.
- **Stuck?** Press **Hint** in the Network+ and Security+ jobs. Hints are free.

## Good to know

- The game works offline. It never scans or contacts a real network, and everything in it is simulated.
- Progress is saved only on your PC, in `%APPDATA%\Godot\app_userdata\Cert Quest`.
- All people, businesses and networks in the game are made up.
- This is a study game. It is not affiliated with or endorsed by CompTIA. CompTIA, A+, Network+ and Security+ are trademarks of CompTIA, Inc.
- Who made the free assets is in [CREDITS.md](CREDITS.md). The Godot Engine license is in [GODOT_LICENSES.txt](GODOT_LICENSES.txt).