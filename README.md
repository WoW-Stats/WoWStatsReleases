<p align="center">
  <img src="assets/icon.png" alt="WoWStats" width="96" height="96">
</p>

<h1 align="center">WoWStats</h1>

<p align="center">
  <strong>Stop guessing why you lost.</strong><br>
  A free recorder and stats app for World of Warcraft PvP, built by AWC competitors.
</p>

<p align="center">
  <a href="https://github.com/WoW-Stats/WoWStatsReleases/releases/latest"><strong>Download the latest release</strong></a> ·
  <a href="https://wowstats.app">Website</a> ·
  <a href="https://wowstats.app/#dashboard">Live demo</a> ·
  <a href="https://discord.gg/gjvQKPWgEn">Discord</a>
</p>

![WoWStats recordings page](assets/recordings-page.jpg)

WoWStats automatically tracks and records your arenas, battlegrounds and duels while you play. When the match ends, your video and stats are ready to review. There are no hotkeys to press and you don't need OBS.

This page hosts the official WoWStats installers. Grab the latest version from the [Releases page](https://github.com/WoW-Stats/WoWStatsReleases/releases/latest).

## What it does

### Record every match
- **Automatic recording.** Recording starts when the match begins and stops a few seconds after it ends.
- **Clips.** Save the best (or worst) moments from any recording.
- **Your library.** Browse and filter every recording and clip on the Recordings page.

### Review what happened
- **Mistakes and strengths.** WoWStats flags missed interrupts, broken crowd control, unused defensives and other key moments. Click one to jump straight to it in the video.
- **Ability timeline.** See every player's casts, cooldowns, crowd control and interrupts in order.
- **Death logs and meters.** Check what led up to each death and who did the damage and healing.
- **Frame Replay.** Watch the match play back from the combat log, on a 2D map or in 3D for supported arenas.
- **Curves.** Follow damage and healing over the course of the fight.
- **Solo shuffle.** Keep the whole lobby together and step through each round.

### Track your climb
- **Dashboard.** Win rate, streaks, peak rating, class win rates, map stats, and the teammates, opponents and comps you see most.
- **Matchup analysis.** Your record by comp, partner and enemy setup.
- **Spell stats.** How often each spell is used across your matches, plus resists and misses on Classic.
- **Armory.** Look up a character's gear, stats, talents, ratings and match history.
- **Arena ladder and activity.** Browse the ladder and see who is climbing.
- **Stream overlay.** Show your rating, session record and session length on stream through OBS.

## Supported game versions

Retail, WoW: Forever, Classic Era, The Burning Crusade, Wrath of the Lich King, Cataclysm and Mists of Pandaria.

Each version keeps its own characters and stats, and you can also view them all together. Classic Era and Forever have no arenas, so WoWStats tracks battlegrounds and duels there. On Forever it tracks world PvP too.

## Free and Pro

Recording, match review and your stats are **free**.

**WoWStats Pro** adds:

- Character Insights, including your toughest matchups and most common mistakes over time
- 100 GB of cloud storage for recordings and clips, with links you can share

Log in with Battle.net in the app to get started. See [current plans](https://wowstats.app/#pricing).

## On the web

You can browse the [arena ladder](https://app.wowstats.app/ladder), [ladder activity](https://app.wowstats.app/activity), armory pages and shared matches in your browser. Tracking and recording matches needs the desktop app.

## Download

| Platform | File | Auto-updates |
|---|---|---|
| Windows 10 and 11 (x64) | `wowstats_<version>_x64-setup.exe` | Yes |
| Linux (x64) | `wowstats_<version>_amd64.AppImage` | Yes |
| macOS | Not available yet | No |

You don't need the `.sig` files or `latest.json`. The app uses those to update itself.

## Install

### Windows

1. Download `wowstats_<version>_x64-setup.exe` from the [latest release](https://github.com/WoW-Stats/WoWStatsReleases/releases/latest) and run it.
2. If Windows SmartScreen shows "Windows protected your PC", click **More info**, then **Run anyway**.
3. Start WoWStats. It finds your World of Warcraft folder and installs the WoWStatsLogger addon for you. If it can't find the folder, it asks you to choose it.
4. Open WoW, or type `/reload` if it's already running, and play a match.

### Linux

1. Download `wowstats_<version>_amd64.AppImage` from the [latest release](https://github.com/WoW-Stats/WoWStatsReleases/releases/latest).
2. Make it executable and run it:

   ```bash
   chmod +x wowstats_*_amd64.AppImage
   ./wowstats_*_amd64.AppImage
   ```

3. If WoWStats can't find your game, choose the World of Warcraft folder inside your Wine prefix, e.g. `~/Games/battlenet/drive_c/Program Files (x86)/World of Warcraft`.

WoW must run as an X11 or XWayland window (the Wine default) for live match tracking. The first time you record, your desktop asks you to share the WoW window.

Recording and playback use GStreamer. On Arch, install:

```bash
sudo pacman -S --needed gstreamer gst-plugins-base gst-plugins-good gst-plugins-bad \
  gst-plugin-pipewire gst-plugin-va gst-libav
```

plus your GPU's VA-API driver (`libva-mesa-driver` for AMD, `intel-media-driver` for Intel). On other distributions, install the equivalent GStreamer base, good, bad, PipeWire, VA-API and libav plugin packages.

## Good to know

- **Your matches.** Matches and recordings are saved on your computer. While you're signed in, finished arenas are uploaded so anyone with the link can view them on app.wowstats.app. Nothing is uploaded while you're signed out. Turn uploads off in Settings > Data & troubleshooting > Upload match summaries.
- **Combat logs.** WoWStats deletes older combat log files after importing them to save space. If you also use Warcraft Logs or want to keep them, turn off Settings > Data & troubleshooting > Delete combat logs after import.
- **In the background.** Close the window to the system tray and WoWStats keeps tracking your matches.
- **Fair play.** WoWStats only reads your combat log and its addon. It never presses keys or plays for you.

Read the [Privacy Policy](https://wowstats.app/privacy) for details.

## Updates

WoWStats checks for a new version when it starts and asks you to install it. Every update is signed and verified before it installs. You can also check by hand in Settings > App > Check for Updates.

If you're on v0.3.7 or older, download and install the latest release by hand once.

## Help and feedback

Check the [FAQ](https://app.wowstats.app/faq), use "Report an issue" in the app, or join us on [Discord](https://discord.gg/gjvQKPWgEn). When reporting a bug, attach the latest log file from Settings > Data & troubleshooting > Open Logs Folder.

---

<sub>World of Warcraft and Blizzard Entertainment are trademarks or registered trademarks of Blizzard Entertainment, Inc. WoWStats is not affiliated with or endorsed by Blizzard Entertainment.</sub>
