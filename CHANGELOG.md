# Changelog

Every version of Mixtape for Android. The newest is at the top, and each one is on the [releases page](https://github.com/ABpowerMF/mixtape-releases/releases).

## 0.55 · Song search & AYN Thor

- Search songs by name: type a song in the Download tab (like "flashing lights") and you get a list of versions with the cover, artist and length. "song" means the album version from YouTube Music, "video" a regular YouTube video (live versions, covers). Tap one to download it; the list stays so you can grab more. Albums still show below, and links still work as before.
- AYN Thor (and other two-screen handhelds): Mixtape uses both screens. The top screen shows what's playing (cover, song, seek bar, controls and what's next), the bottom screen has your library in the Cocoon style. Open the player with Y and the top screen switches to the lyrics.
  - SELECT swaps the screens. Settings → thor: which screen gets the player, what it shows while you browse (cover, lyrics or a big clock), dimming the library screen after 30 seconds while music plays, and swapping A and B.
  - On the Thor the app starts in the Cocoon style (you can still pick another style in Settings → look).

## 0.54 · Battery

- Uses less battery, with every feature still there:
  - Cocoon style: the cursor pulses twice when it lands, then holds still. Before, every tile kept the screen redrawing non-stop.
  - The visualiser runs at about 24 frames a second and rests in between, and stops completely in the background or with the screen off.
  - Karaoke lyrics glide at 30 updates a second, and only while you're looking at them.
  - The cassette reels turn in small steps, and only while they're meant to spin.
  - RG Rotate: the closed-screen check only runs while the screen is on, and only every few seconds when nothing plays. On phones it barely runs at all.
  - Closed screen: the song position updates twice a second only with lyrics on (once a second is enough otherwise).

## 0.53 · Square screens & fixes

- Fixed: updating from inside the app stopped with "The coroutine scope left the composition".

- Square screens (RG Rotate): the player screen now fits. The cover sits on the left with the song beside it, and the seek bar and buttons are below, all on one screen. Scroll down for the artist.
- Closed screen: the lyrics always fit next to the cover. The line being sung stays in the middle and only whole lines show around it, never half a line.
- Cocoon style: playlist and album tiles are just the covers (the name only shows on tiles without a cover). No mini player at the bottom: use the "now playing" tile, tap the song name in the bottom bar, or press Y.

## 0.50 – 0.52 · RG Rotate

- RG Rotate: close the screen and Mixtape shows its player instead of the clock, with cover, song, a draggable seek bar, controls and lyrics. The shoulder buttons skip songs while it's closed.
- Cocoon style (Settings → look): a console look with tiles, glass panels, tabs on top (L / R switch them) and a bar that says what A, B, X and Y do.
- Console buttons work everywhere.
- Fixes for updating from inside the app.

## 0.49 · Safer to share

- Listen together: you can only be found while the listen-together screen is open, and every session uses its own secret link.
- Signing key and API keys moved out of the code.

## 0.48

- The vault asks for your fingerprint or PIN when you open it.
- The downloader update now sits next to the app update (Settings → updates).
- When a new version is out you're told once, with a notification or in the app (whichever comes first).

## 0.47 · Updates itself

- Mixtape checks this page for new versions and installs them from inside the app.

## 0.45 – 0.46 · Last.fm

- Last.fm scrobbling, plus a tutorial page on how to connect it.

## 0.44 · Tutorial

- An 11-page tutorial that walks you through everything.

## 0.42 – 0.43 · Albums and the vault

- Delete an album and choose to keep or remove its songs. Mixtape warns you if any of them are in a playlist.
- Vault: hide albums and playlists behind a PIN (4–10 digits) or your fingerprint. Hold one to take it back out.

## 0.41

- Albums imported from Spotify look like your local albums.

## 0.40 · The big one

- Share a playlist as a tape with a QR code, and scan friends' tapes.
- Karaoke: a mic button and a vocals slider in the lyrics.
- ASCII visualiser above the mini player.
- Optional tape-stop effect when you pause (off by default).
- Spotify playlists sync by themselves.
- Library cleanup in Settings.
- A "continue listening" widget.
- Listen together on the same Wi-Fi: play on both phones, or use one as the speaker.
