<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Restarted% · JJukes · apps, tools, desktops">
</picture>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/title-about-dark.svg">
  <img src="assets/title-about-light.svg" height="22" alt="About">
</picture>

I build software that replaces paper and busywork, and I like it to feel finished: clean, quiet and fast.

- **At work:** building a full-stack traceability system for a major steel fabricator, replacing paper-based tracking from the shop floor to reporting.
- **Learning:** SharePoint and the Microsoft Power Platform.
- **On the side:** a self-hosted smart home, a finance game, desktop tooling on Linux, video editing in Premiere Pro and animation in Blender.

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/title-builds-dark.svg">
  <img src="assets/title-builds-light.svg" height="22" alt="Selected builds">
</picture>

Most of these live in private repos. Here's what they look like.

### Spotify Island
A floating Spotify mini-player styled after Nothing hardware: dot-matrix lettering, a dot visualiser and one red accent. It docks to any screen edge, hides when you shake it and expands on hover. Runs on Windows, and on Linux (Hyprland), where it draws on the GPU at 60 fps.

<p>
  <img src="assets/spotify-island.png" width="640" alt="Spotify Island expanded: album art, track, output device, time and controls">
  <br>
  <img src="assets/spotify-island-compact.png" width="400" alt="Spotify Island compact pill">
</p>

`Python` · `GTK4 + cairo` · `MPRIS / D-Bus` · `Windows media controls` · `Spotify Web API`

### JukesWallet
A pixel-art RPG for personal finance on Android. Spending on wants hurts your hero, saving heals them and builds your village. Transactions sync from Revolut through open banking, with budgets, a daily allowance and payday built in.

<img src="assets/jukeswallet.png" width="100%" alt="JukesWallet screens: hero creation, village, adventure log, ledger, hero stats and knocked-out state (sample data)">

`Kotlin` · `Jetpack Compose` · `Room` · `Enable Banking` · `screenshot tests`

### Jukes Home
A self-hosted smart-home app on top of Home Assistant, for phones, the TV and an Android wrapper that updates itself. Lights by room, scenes, Spotify on the TV, a photo screensaver and local voice control with a wake word. Nothing is exposed to the internet.

<table>
  <tr>
    <td width="300" valign="top"><img src="assets/jukes-home.png" width="280" alt="Jukes Home on a phone: rooms, lights with dimming pills, scenes and away mode (demo lights)"></td>
    <td valign="top">

- Lights grouped by room, with brightness, colour temperature and colour
- Scenes, an away mode and a bar showing what's on
- Voice: Whisper speech-to-text and openWakeWord, running locally
- Spotify playback on the TV and an Immich photo screensaver
- Docker deployment behind Caddy, with tests for every API

`Node.js` · `Home Assistant` · `Docker` · `Whisper` · `Android`

  </td>
  </tr>
</table>

### Restarted% desktop
My Arch Linux desktop (Omarchy on Hyprland), rebuilt in QML: one bubble per bar widget, OxygenOS-style drawers, a dot-matrix lock screen and a % screensaver.

<img src="assets/desktop-bar.png" width="100%" alt="The bubble bar: workspaces, system stats, clock, weather, agents, network and battery bubbles">

<table>
  <tr>
    <td valign="top"><img src="assets/desktop-control-center.png" width="300" alt="Control Center drawer: brightness, volume, toggles, sound output and battery"></td>
    <td valign="top"><img src="assets/desktop-screensaver.gif" width="480" alt="The dot-matrix % screensaver assembling and dissolving"></td>
  </tr>
</table>

`QML / Quickshell` · `Hyprland` · `Bash` · `Python`

### Also built
- **LootRoll**: a Fabric mod for Minecraft where naturally generated chests open as a slot machine, with rarity tiers and per-player loot. `Java` · `Fabric`
- **QRProject**: a QR scanner and label printer for tracking and sorting steel. `Python`
- **Jukes-Bot**: a Discord bot for the Restarted% server. `JavaScript`
- **MC-Server**: world backups for a Minecraft server with Rust-style map wipes.

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/title-toolbox-dark.svg">
  <img src="assets/title-toolbox-light.svg" height="22" alt="Toolbox">
</picture>

<p>
  <img src="https://img.shields.io/badge/Python-0d0d0d?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Kotlin-0d0d0d?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin">
  <img src="https://img.shields.io/badge/Java-0d0d0d?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/JavaScript-0d0d0d?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript">
  <img src="https://img.shields.io/badge/Node.js-0d0d0d?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/QML-0d0d0d?style=for-the-badge&logo=qt&logoColor=white" alt="QML">
  <img src="https://img.shields.io/badge/Android-0d0d0d?style=for-the-badge&logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/Docker-0d0d0d?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Home_Assistant-0d0d0d?style=for-the-badge&logo=homeassistant&logoColor=white" alt="Home Assistant">
  <img src="https://img.shields.io/badge/Arch_Linux-0d0d0d?style=for-the-badge&logo=archlinux&logoColor=white" alt="Arch Linux">
  <img src="https://img.shields.io/badge/Hyprland-0d0d0d?style=for-the-badge&logo=hyprland&logoColor=white" alt="Hyprland">
  <img src="https://img.shields.io/badge/SharePoint-0d0d0d?style=for-the-badge" alt="SharePoint">
  <img src="https://img.shields.io/badge/Power_Platform-0d0d0d?style=for-the-badge" alt="Power Platform">
  <img src="https://img.shields.io/badge/Blender-0d0d0d?style=for-the-badge&logo=blender&logoColor=white" alt="Blender">
  <img src="https://img.shields.io/badge/Premiere_Pro-0d0d0d?style=for-the-badge" alt="Premiere Pro">
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/title-contact-dark.svg">
  <img src="assets/title-contact-light.svg" height="22" alt="Contact">
</picture>

Email **jamesjuksie+git@gmail.com** · X [@Restarted27](https://x.com/Restarted27)
