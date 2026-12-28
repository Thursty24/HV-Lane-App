<img src="zimaos/icon.png" width="96" alt="">

# HV LANE

**Your videos, hosted on your own terms.**

HV LANE brings your home videos and films together in one library, on your own server. Watch them in a web browser or with the app for Android phones and Google TV, at home and away. There is no cloud account, no subscription and no advertising.

[Install the server](#1-install-the-server) · [Install the Android app](#2-install-the-android-app) · [Install it on Google TV](#3-install-it-on-google-tv) · [Watching away from home](#watching-away-from-home)

## What it does

### Your library

- Finds the videos in your folders by itself, and looks for new ones regularly
- Reads the poster, description, chapters and recording date that are stored inside a video
- Keeps every poster and thumbnail in its own shape, portrait or landscape
- Tags, a creator and your own poster for each video
- Searches titles, descriptions, tags and creators, and suggests related videos

### Photos

- Add a library of photos (JPEG and PNG). It stays apart from the videos, under its own Photos item
- Your folders are the albums, one inside the other
- Photos show in their own shape and the right way up, in a viewer you swipe through
- Share an album or one photo with family through a link, no account needed. Where a photo was taken and with which phone or camera is left out, and the link works until you stop it
- In the Android app too

### Collections and series

- Bring videos together in a collection, such as a holiday, in the order you like
- Make a series, and the next video is ready when one ends
- Give each its own poster

### Watching

- Continue where you stopped, on any device
- Plays the original file when your device can, and converts it when it cannot
- Chapters with their own colours in the timeline
- Bookmarks with notes, which only you can see
- Subtitles inside the video or beside it: SRT, ASS, SSA and WebVTT
- A choice of audio track, quality and playback speed
- Casting from the Android app to a TV with Google Cast

### On your TV

- An app for Google TV, made for the remote, with your videos, collections, series and photos
- Jump to a chapter from a strip of pictures, and choose subtitles, audio and speed
- Dolby Digital, Dolby Digital Plus and DTS go to your soundbar or receiver as they are, when it can take them
- Your albums as a slideshow
- Sign in with a code from your phone or computer, so there is no password to type with the remote

### Sharing

- A link lets family and friends watch a video, collection or series without an account
- Add a password, an end date, a limit on views or a download button, and stop the link at any time
- Visitors see only what you shared

### Yours to run

- An account for each person, with a choice of which libraries they can see
- Daily backups, which you can download and restore, also on another server, and copy to a second disk by themselves
- A dark design with several colour themes
- Your video files are only read, never changed

### Good to know

- Converting uses the processor of the server, not a graphics card. A large video, such as 4K HDR, can be heavy work for a small server.
- Subtitles that are stored as pictures, such as PGS and VobSub, are not supported.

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

1. Download the APK from the [latest release](https://github.com/Thursty24/HV-Lane-App/releases/latest) on your phone. It needs Android 8 or later.
2. Open it, and allow your browser to install apps if Android asks.
3. Sign in. At home, the app finds a server that uses port 3000 by itself; otherwise type its address. Or choose Guest to open a link that you were sent.

From version 0.3.6, the app looks here for a new version every few hours. When there is one, tap Update: it downloads it, checks that it really is HV LANE, and Android asks you to install it. The first time, Android asks you to allow HV LANE to install updates. You can turn the check off in the app's Settings, or download a new version from this page yourself and install it over the old one.

## 3. Install it on Google TV

The TV uses the same APK as the phone. The sign-in code needs version 0.5.0 of the server.

1. Copy the APK from the [latest release](https://github.com/Thursty24/HV-Lane-App/releases/latest) to the TV, with a USB stick or an app that sends files to the TV.
2. Open it with a file manager on the TV, and allow that app to install apps if the TV asks.
3. Open HV LANE and choose your server. The TV shows a code.
4. On your phone, open HV LANE and go to Settings, Add a TV. On a computer, go to Settings, Account. Enter the code.

## Watching away from home

HV LANE does not provide HTTPS itself. Put a reverse proxy, such as Nginx Proxy Manager or Caddy, in front of it, and do not open port 3000 to the internet. Set `TRUST_PROXY` to the address that the proxy connects from.

## Update

From version 0.3.6, administrators see a notice in the web interface when a new version is out. HV LANE asks GitHub once a day; turn this off under Settings, About.

Make a backup under Settings, Backups. Then have ZimaOS or CasaOS update the app, or run `docker compose pull` and `docker compose up -d`. HV LANE also makes a backup itself before it changes its database.

## Licence

Free for personal use. Copyright TAZGER. All rights reserved. See [LICENSE](LICENSE).
