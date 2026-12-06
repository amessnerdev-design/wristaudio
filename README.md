# WristAudio

Offline audio player for Apple Watch with an iPhone companion app.

- Import audio files (music, podcasts, lectures) on the iPhone from the Files app.
- Send them to the Apple Watch app over WatchConnectivity. Transfers queue in the background and finish even when the watch app is closed.
- Play offline on the watch with a full player: seek, skip 15s, speed, volume, next/previous.
- iPhone app has a library list, settings, a mini player and an expandable Now Playing view.
- Settings (accent color, default speed, auto-play, haptics) sync from the phone to the watch.
- Deletions sync both ways.

## Build

`.github/workflows/build.yml` writes the sources, generates the Xcode project with xcodegen, builds an unsigned .ipa on a Mac runner and publishes it as a release asset.

Install the .ipa with WatchBridge (or Sideloadly). Free Apple ID installs last 7 days.

## Layout

- `Shared/` models, library store, WatchConnectivity sync, audio player
- `Phone/` iPhone app (Library, Now Playing, Settings)
- `Watch/` watch app (Library, Player, Settings)
