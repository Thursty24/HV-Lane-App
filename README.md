<img src="zimaos/icon.png" width="96" alt="">

# HV LANE

**Your videos, hosted on your own terms.**

A personal video library that runs on your own server. Watch your videos in a web browser or with the Android app, at home and away.

- Collections, series, chapters, bookmarks, tags and your own posters
- Plays the original file when your device can, and converts it when it cannot
- Subtitles, audio tracks, playback speed and casting to a TV with Google Cast
- Links that let family and friends watch without an account
- No cloud account and no subscription. HV LANE never changes your video files.

## 1. Install the server

The server needs a computer with an Intel or AMD processor and Docker.

### ZimaOS and CasaOS

1. Open the App Store, choose to install a customized app, then Import.
2. Paste the contents of [zimaos/docker-compose.yml](zimaos/docker-compose.yml).
3. Change `/DATA/Media` to the folder that holds your videos.
4. Install, and open HV LANE from your apps.

### Docker Compose

1. Put [docker-compose.yml](docker-compose.yml) and [.env.example](.env.example) in a folder on the server.
2. Copy `.env.example` to `.env` and set `VIDEOS` to the folder that holds your videos.
3. Run `docker compose up -d` and open `http://<address of the server>:3000`.

### First steps

Create the administrator from a device at home. Then add a library and choose the folder `/media/videos`.

## 2. Install the Android app

1. Download the APK from the [latest release](https://github.com/Thursty24/hv-lane-app/releases/latest) on your phone. It needs Android 8 or later.
2. Open it, and allow your browser to install apps if Android asks.
3. Sign in with the address of your server, or choose Guest to open a link that you were sent.

The app is not in the Play Store, so it does not update by itself. Install a new version over the old one. Only download it from this page.

## Watching away from home

HV LANE does not provide HTTPS itself. Put a reverse proxy, such as Nginx Proxy Manager or Caddy, in front of it, and do not open port 3000 to the internet. Set `TRUST_PROXY` to the address that the proxy connects from.

## Update

Make a backup under Settings, Backups. Then have ZimaOS or CasaOS update the app, or run `docker compose pull` and `docker compose up -d`. HV LANE also makes a backup itself before it changes its database.

## Licence

Free for personal use. Copyright TAZGER. All rights reserved. See [LICENSE](LICENSE).
