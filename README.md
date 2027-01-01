# LumierTV Player for Android TV, phones and tablets

![LumierTV Player](images/preview.png)

A fast, dark IPTV player for Android TV, Google TV and Fire TV, made for the remote control. You add
**your own** playlists; the app plays them.

**New: there is now a version for Android phones and tablets too**, used by touch.
[How to install it](#on-a-phone-or-tablet)

> **LumierTV Player comes with no channels, playlists or content of any kind.** You need a playlist
> from a provider whose content you are allowed to watch.

**[Download the newest version](https://github.com/lumiertv-dev/lumiertv-android/releases/latest)** ·
[What's new](https://github.com/lumiertv-dev/lumiertv-android/releases) · [Licence](LICENSE)

## What it does

* **Playlists** by M3U / M3U8 link or Xtream Codes login, several at once. Type them on the TV or on your
  phone (scan a QR code). Each playlist can update itself every 4, 12 or 24 hours.
* **Live TV** with a TV guide or a channel list, small picture, quick channel changes, favourites and search.
* **TV guide** from your provider (XMLTV), with programme details, now and next.
* **Catch-up** for channels that offer it.
* **Movies and series** with posters, descriptions and cast, trailers, continue watching, next episode,
  sorting and search by title, actor or director.
* **Sound and subtitles**: choose tracks, find subtitles online (OpenSubtitles.com), shift or sync their
  timing and change their look.
* **Parental control** with a PIN, five colour themes, very large playlists.

| Live TV | Movies | Themes |
| --- | --- | --- |
| ![Live TV with the guide](images/live-tv.png) | ![Movies](images/movies.png) | ![Colour themes](images/themes.png) |

*The pictures show made-up test channels and movies.*

## Which devices

**TVs**

TVs, boxes and sticks with **Android TV or Google TV, Android 7.0 or newer**, and **Fire TV** devices that
run Fire OS 6 or newer.

* Newer Fire TV sticks with **Vega OS** (for example the Fire TV Stick 4K Select) can't run Android apps, so
  the app doesn't work on them.
* For Samsung TVs there is [a version of its own](https://github.com/lumiertv-dev/lumiertv-tizen).

**Phones and tablets**

Android phones and tablets with **Android 7.0 or newer**. They have a file of their own, with `_phone` in its
name. It does the same as the TV version, but you use it by touch. The app always shows sideways (landscape).
There is no version for iPhone and iPad.

The TV version is tested on Google's Android TV emulator and used on real Android TV boxes. The phone and
tablet version is new and has so far been tested on emulators only.

## Install it

The app is not in an app store. You install its file (APK) yourself, once; after that the app updates itself.

| Your device | File to download |
| --- | --- |
| TV, TV box, Fire TV | [lumiertv-1.0.7.apk](https://github.com/lumiertv-dev/lumiertv-android/releases/download/v1.0.7/lumiertv-1.0.7.apk) |
| Phone or tablet | [lumiertv-1.0.7_phone.apk](https://github.com/lumiertv-dev/lumiertv-android/releases/download/v1.0.7/lumiertv-1.0.7_phone.apk) |

### On a phone or tablet

1. Open this page on the phone or tablet and tap the file for **Phone or tablet** in the table above.
2. Open the downloaded file.
3. The first time, Android asks whether your browser may install apps. Allow it, go back and tap **Install**.
4. Open LumierTV Player, hold the device sideways and add your playlist.

### On a TV, with a downloader app

1. On the TV, open the app store and install a downloader app, for example **Downloader** by AFTVnews.
2. Open it and type this address:
   `https://github.com/lumiertv-dev/lumiertv-android/releases/download/v1.0.7/lumiertv-1.0.7.apk`
3. When the download is ready, choose **Install**.
4. The first time, the TV asks whether the downloader app may install apps. Open the setting it offers, switch
   the downloader app on, go back and choose **Install** again.
   * If the TV doesn't offer the setting, on Android TV and Google TV look for **Settings > Apps > Security &
     restrictions > Unknown sources**.
   * On Fire TV look for **Settings > My Fire TV > Developer options > Install unknown apps**.
   * The names differ a little from TV to TV.
5. Open LumierTV Player and add your playlist.

If there is a newer version than the one in the address, the app offers it to you by itself.

### On a TV, from a computer with ADB

1. Download **lumiertv-….apk** (the file without `_phone`) from the
   [newest release](https://github.com/lumiertv-dev/lumiertv-android/releases/latest).
2. Switch on ADB debugging in the TV's developer options.
3. Run `adb connect TV-ADDRESS:5555`, accept the question on the TV, then run `adb install` with the name of
   the file you downloaded.

## Updates

The app looks for a newer version each time you open it and shows what's new. Choose **Update now** and it downloads and
checks the new version; then confirm Android's own question. Your playlists, favourites and settings stay.
You can also look yourself: **Settings > About > Check for updates**.

* The first time, Android asks you to allow LumierTV Player to install its own updates. The app takes you to
  that setting.
* **Don't remove the old version first.** Removing the app also deletes its playlists and settings.

## Remote control

| Where | Keys |
| --- | --- |
| Everywhere | Arrows and OK · Back goes back · Back on the Live TV menu item closes the app |
| Live TV | OK: small picture, OK again: full screen · hold OK: channel menu · Back: categories |
| Watching a channel | Up / Down or CH: change channel · Left: channel list · Right: TV guide · OK: information |
| Watching a movie | OK: pause · Left / Right: jump · Down: sound and subtitles |
| Watching a trailer | OK: pause · Left / Right: jump 10 seconds · Back: close |

## Touch (phones and tablets)

| Where | Touch |
| --- | --- |
| Everywhere | Tap to choose · drag to scroll · Android's Back goes back |
| Live TV | Tap a programme: small picture, tap again: full screen · hold: channel menu · drag the guide for more channels and times · **Categories** button for the groups |
| Watching a channel | Tap the picture for the buttons: channel list, TV guide, previous and next channel |
| Watching a movie | Tap the picture for the buttons: pause, 10 seconds back or forward, sound and subtitles · drag the bar to jump |

## Privacy

* Your playlists and passwords stay on your device, passwords and links are stored encrypted.
* The app has no ads of its own, no accounts and no usage statistics.
* It connects to your provider; to TMDB for movie information; to OpenSubtitles.com when you look for
  subtitles; to YouTube when you press "Trailer" (YouTube may show ads there); to its update page when you open the app,
  and to GitHub to download an update; and to its phone setup service only while you use "Use my phone" or
  "Send to support" (both end-to-end encrypted).

## Good to know

* Dolby Digital, DTS and TrueHD sound also plays on boxes that can't decode it themselves.
* 4K and HDR need a device and a screen that support them.
* If subtitles you found online are early or late, press Down while watching (on a phone, tap the sound and
  subtitles button) and open the subtitle timing.
* If something doesn't work, open **Settings > App log > Send to support**. It shows a code for the person who
  helps you. Passwords, user names and links with logins are never in the log.

## Credits and licence

This product uses TMDB and the TMDB APIs but is not endorsed, certified, or otherwise approved by TMDB.
Subtitles are provided by OpenSubtitles.com. Trailers are played by YouTube's own player. Some sound formats
are decoded with [FFmpeg](https://ffmpeg.org) (LGPL 2.1 or later).

LumierTV Player is free and closed source. You may use it and pass on the unmodified `.apk` file, also in app
catalogues; see [LICENSE](LICENSE). Android TV, Google TV, Fire TV and YouTube are trademarks of their owners;
this app is not made or endorsed by Google or Amazon.
