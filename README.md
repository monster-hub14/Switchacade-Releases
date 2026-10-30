# Switchacade

Official Nintendo Switch homebrew downloads for the eight-game arcade: Tic Tac Toe, Hangman, Connect Four, Battleship, Checkers, Dots and Boxes, UFO Wars and Spoons.

## Install the updater once

Download **Switchacade-VERSION.zip** from [the latest release](https://github.com/monster-hub14/Switchacade-Releases/releases/latest). Close Switchacade and copy the complete **switch** folder to the SD card root, merging/replacing files. Keep `/switch/Switchacade/` and install every file, including the launcher, game slot and verification metadata. Launch **Switchacade** from hbmenu normally.

`Switchacade.nro` is now the small launcher. The separate `SwitchacadeGame.nro` release asset is for the automatic updater; do not use it to replace the launcher.

## Automatic updates are optional

Automatic updates are **ON by default** in 1.6.0. To disable them:

1. On game selection, press **B — Updates**, or tap that button.
2. Press **X** until **AUTOMATIC UPDATES: OFF** appears.
3. Press **B** or **Minus** to return.

The choice is saved across app and Switch restarts. While off, automatic startup checks and installation stop. If a transfer was already running, close/reopen the app after switching off to stop it. Manual updates remain available.

To update manually, open **B — Updates** and press **A** to check/download. When verified and ready, press **A** again to install/restart. Manual checks do not turn automatic updates back on. To enable automatic behavior again, use X; startup checking resumes on next launch.

With automatic updates on, published stable releases download when you open the app with internet. A verified download waits for idle game selection and a five-second restart countdown. **B** postpones and opens the update panel. Games, lobbies, invitations, help and joining are never interrupted.

**Y** in the update panel restores the previous verified version and turns automatic updates off. The launcher retains two slots, verifies app identity/checksums and falls back from an invalid selection or a failed start before the first game frame. Reinstall the complete ZIP if neither slot is valid.

LAN multiplayer continues working offline. Client Switches need no GitHub login, Nintendo account or Nintendo Switch Online subscription. Update servers do not host game sessions. System Breach has its own independent app and update channel.

## Downloads

- `Switchacade-VERSION.zip`: complete first-install/recovery installer.
- `SwitchacadeGame.nro`: automatic game payload.
- `update.txt`: version, size and SHA-256 descriptor.
- `SHA256.txt`: download checksums.

Source and debug files remain private. This is community homebrew, not Nintendo software. Native and desktop checks are provided; this exact arcade updater still needs its first physical Switch update/relaunch test.
