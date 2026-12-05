# iRx-MP 0.3.9 Custom

iRx-MP is a customized 0.3.9 multiplayer client/server codebase for Grand Theft Auto: San Andreas. It retains the original SA-MP-compatible networking and scripting interfaces where required for compatibility.

This repository contains the client and dedicated-server source code. The upstream codebase is archived and is not actively maintained; use the resulting builds at your own risk.

## Windows builds

GitHub Actions builds the 32-bit Windows client DLL, dedicated server, and debug launcher using Visual Studio 2022 (Win32/x86).

Download the **iRx-MP Windows x86** artifact from the Actions run.

The client module is intentionally named `samp.dll`: the existing launcher and game integration load that filename. This is a compatibility filename, not the product branding.

## Screenshots

![Screenshot 1](https://raw.githubusercontent.com/dashr9230/SAMPC/refs/heads/main/images/sa-mp-000.jpg "SetPlayerCameraPos rotation test")
![Screenshot 2](https://raw.githubusercontent.com/dashr9230/SAMPC/refs/heads/main/images/sa-mp-001.jpg "Chatbubble test")
![Screenshot 3](https://raw.githubusercontent.com/dashr9230/SAMPC/refs/heads/main/images/sa-mp-002.jpg "SetVehicleFeature test")

## Changelog

**iRx-MP 0.3.9 Alpha 1**
- Chat handling changes and direct-drawing mode (unfinished).
- Reads selected settings from `sa-mp.cfg`.
- Scoreboard, 3D text handling, and player-marker synchronization are unfinished.
- Aim synchronization remains compatible with the SA-MP 0.3.7 baseline.
- Includes RenderWare code for rendering models and 2D sprites in text draws.

**iRx-MP 0.3.9 Alpha 2 (Client)**
- Death-window font settings: `fontface`, `fontweight`, and `fontsize`.
- Adds the `/testdw` client command.

**iRx-MP 0.3.9 Alpha 3 (Client)**
- Chat window supports render-to-surface by default and optional direct drawing via `directmode=1`.
- Scrollable chat, keyboard mapping, timestamps, page-size settings, and audio-stream message controls.
- Adds Discord presence and improved audio-stream shutdown handling.
- Adds the `/fontsize` client command.

**iRx-MP 0.3.9-A4 (Client) / A2 (Server)**
- Adds `SetPlayerChatBubble()`.
- Adds the `messageholelimit` server configuration key.
- Updates `playertimeout` handling and fixes saving of `nohudscalefix`.

## Compatibility notes

The iRx-MP branding does not rename protocol identifiers, script natives, configuration keys, registry paths, archive names, or the legacy client DLL filename. Those are retained intentionally to avoid breaking existing game integration and compatible scripts/servers.
