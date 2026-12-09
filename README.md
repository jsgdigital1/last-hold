# Last Hold

Windows playtest downloads.

**Hold the line. Co-op drone defense.**

**[Download Last Hold Launcher](https://github.com/jsgdigital1/last-hold/releases/download/launcher-v1.1.0/Last.Hold.Launcher.exe)**

1. Save the launcher in a folder of your own on a Windows 10/11 computer (64-bit) and open it.
2. Choose **Install game**. Once the download finishes, choose **Play**.
3. Open the launcher again to check for updates. Close the game before installing an update.
4. When **Update launcher** appears, select it to update and reopen the launcher automatically.

**Windows SmartScreen.** The launcher is not code-signed yet, so Windows may show
"Windows protected your PC" the first time you open it. Choose **More info**, then
**Run anyway**.

Last Hold is made with Unreal Engine 5 and needs a graphics card that runs current
Unreal Engine 5 games. Window mode, resolution and frame limit are saved automatically.
An installed game can be played offline. Interrupted downloads continue where they
stopped. **Repair** replaces damaged game files without touching your saves. Updates
download only the parts of the game that changed.

The launcher uses .NET Framework 4.8, included in current Windows 10/11 installations;
no other software or GitHub account is needed. Launcher updates are verified before they
replace the launcher, and the previous launcher comes back if the new one fails to start.

## Co-op

In the game, press **Esc** and choose **Co-op: host or join**. One player hosts and shares
their address; the others type it and choose **Join**. Allow the Windows Firewall prompt
the first time you host.

Over the internet the joiners must be able to reach the host's **UDP port** (7777 by default; the host can change it
in the co-op panel's PORT box, and joiners then type `address:port`):

- the host forwards that UDP port on their router to their PC and shares their public address, or
- everyone joins the same virtual network, such as [Tailscale](https://tailscale.com) or
  [ZeroTier](https://www.zerotier.com), and uses the host's address on that network.

## Files

Saves and game settings: `%LOCALAPPDATA%\LastHold\Saved`
Installed game: `%LOCALAPPDATA%\LastHoldLauncher\game`

This repository distributes compiled playtest builds; the development repository is
separate. Engine and asset notices are included with the game in its `Licenses` folder.

[Release notes and earlier builds](https://github.com/jsgdigital1/last-hold/releases)
