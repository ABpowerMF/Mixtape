# Changelog

Every version of Mixtape. The newest is at the top, and each one is on the [releases page](https://github.com/ABpowerMF/Mixtape/releases). Android versions are numbered 0.xx; Windows versions say Windows.

## 0.70 · Four fixes

- Swipe a song to the right to add it to the queue works again, from anywhere on the song. It only counted from the very left edge, which Android's back gesture was taking.
- The "PLAYLIST" tag above a playlist's name is gone.
- FLAC is back in the first-run setup's download quality (it was always in Settings, but setup left it out).
- Scan a tape: the camera view is in the middle of the screen now.

## Windows 0.2.8

- Import from Spotify now gives you the choice: paste a link (no account, like before) or log in with Spotify. Logging in lists all your playlists in one place, private ones and your Liked Songs too; tick the ones you want.
- Spotify only lets each developer app have 5 people, so you make your own free Spotify app once (needs Premium, about two minutes) and paste its Client ID. Mixtape shows the steps. The same Client ID works in Mixtape on your phone.
- Playlists from your account keep syncing through your login, so private ones stay up to date too. Settings → Sharing & devices → Spotify account to log out.

## 0.69 · Log in or paste a link

- Import now shows both choices: paste a Spotify link (no account needed), or log in with Spotify to see all your playlists, private ones and your Liked Songs too. Logging in used to be folded away; now it's right there with the steps.
- The same Spotify Client ID works in Mixtape for PC 0.2.8, which can log in too now.

## Windows 0.2.7

- Update in the app: when a new version is out, press Update. Mixtape downloads it, checks it against its published checksum, closes, installs over itself (no uninstalling) and opens again. Your music, playlists and settings stay.
- Fixed buttons in Settings that did nothing since 0.2.2 (outside Player & sound): cleanup, vault PIN, backups, Last.fm, Listen together and more.

## Windows 0.2.6

- Translate works for whole songs: long lyrics went to Google in one go, which it turned down ("error decoding response body"). They now go in small pieces, and if Google's first way in says no, Mixtape tries a second one.

## Windows 0.2.5

- Dragging a song in the queue and scrolling at the same time: the song now stays under your mouse instead of being left behind.
- Hold a song near the top or bottom of the queue and the list scrolls by itself, so you can take a song far up or down.

## Windows 0.2.4

- The volume slider works again. Since 0.2.0 the sound goes through the equaliser, and the volume wasn't being applied there; dragging the slider also redrew it under your mouse.
- Scroll over the volume slider to turn it up or down.

## Windows 0.2.3

- Drag songs up and down the queue to change the order: in the Queue panel, in "Next in queue" under Now playing, and in the full-screen player's Queue tab. Grab a song anywhere (a grip shows when you point at it) and let go where you want it.

## Windows 0.2.2

- Clicking a song plays that song. With shuffle on it used to play a random one instead, like pressing skip.
- Hover over a song and its number turns into a play button (pause on the song that's playing). Ctrl-click or Shift-click to pick several songs.
- The equaliser has its own button in the player bar, next to the queue: presets, the 10 bands and crossfade in a pop-up. The button lights up when the equaliser is on.

## Windows 0.2.1

- "Complete the album" goes away once you have the whole album. Mixtape checks quietly when you open an album, so it also hides on albums you already finished.
- Completing an album also fixes the track numbers of the songs you already had, so the album plays in the right order.

## Windows 0.2.0 · Everything from the phone

- Linked devices: link your phone, Rotate or Thor with a 6-digit code (or its QR), then playlists, liked songs, plays and missing songs sync whenever both are on the same Wi-Fi. Encrypted, straight between your devices, no account. Choose per device what comes over, auto sync, and whether plays count on both.
- Listen together: the same song at the same moment with another Mixtape on your Wi-Fi (a phone or another PC). Songs only one side has stream over, get downloaded for the other, or are skipped: you choose. The other side can be a remote and add songs to the queue.
- Equaliser with 10 bands and presets, crossfade, and tape stop (pausing slows down like a tape deck). Settings → Player & sound.
- Karaoke: a tab in the full-screen player that turns the vocals down with a slider, and sweeps across the line being sung.
- Translate lyrics, under each line, to the language you pick.
- ASCII visualiser tab in the full-screen player (turn it on in Settings → Player & sound).
- Wrapped: your year in slides (Stats → Play your Wrapped), counting your linked devices too.
- Last.fm scrobbling (Settings → Sharing & devices).
- The vault: hide playlists and albums behind a PIN. They also stay off your linked devices.
- Tapes: share a playlist as a cassette picture with a QR code, and add a friend's tape from a picture or its code.
- Library cleanup: duplicates, messy titles like “(Official Video)”, missing covers and broken files, fixed in one go (removed files go to the Recycle Bin).
- Edit a song's tags (right-click → Edit tags), import playlist files (CSV, TXT, M3U), and back up or restore your playlists, likes, stats and settings.
- Terminal and Rounded styles, six fonts and more accent colours.
- About the artist: a short bio in the Now playing panel.

## 0.68 · Albums your way

- Complete the album: on an album (⋮ menu), Mixtape finds it on YouTube Music and downloads the songs you don't have yet into the same album. Works for Spotify albums too.
- Remove from Albums: takes an album out of the Albums list but keeps its songs in Songs and your playlists, for when you only want one or two songs from it.
- Importing a Spotify playlist now asks if its downloads should be sorted into albums (a folder per album, shown in Albums) or stay together as just the playlist. Change it later from the playlist's ⋮ menu.
- Works with Mixtape for PC 0.2.0: link your PC like any other device, and listen together with it.

## 0.67 · The real songs

- Downloads get the normal studio song, like on Spotify: Mixtape asks YouTube Music's own song search and picks the version with the same title, artist and length. Live and concert versions, music videos, remixes, sped-up or slowed versions and covers are skipped (unless that's the version you asked for).
- The explicit (uncensored) version is picked when there is one, for songs and albums. Album search no longer shows the clean copy of an album that has an explicit one.

## Windows 0.1.3 · The real songs, and full albums

- Downloads get the normal studio song, like on Spotify: Mixtape asks YouTube Music's own song search and picks the version with the same title, artist and length. Live and concert versions, music videos, remixes, sped-up or slowed versions and covers are skipped (unless that's the version you asked for).
- The explicit (uncensored) version is picked when there is one, for songs and albums. Search shows an E on explicit songs and albums, and leaves out the clean copy of an album that has an explicit one.
- Complete the album: on an album page (or right-click it in your library), Mixtape downloads the songs of that album you don't have yet, into the same album.
- Remove from Albums: keeps an album's songs in your playlists and All songs, but out of the Albums section (handy when you only want one or two songs from it). Settings → Library & folders puts them back.
- Importing a Spotify playlist asks where the songs you download for it go: as albums in your library, or just the playlist. You can change it later from the playlist's ⋯ menu.
- Songs from the same album group together even when some have featured artists.

## 0.66 · Albums are back

- Searching for an album in the Download tab finds albums again (it came back empty). Mixtape now asks YouTube Music's own search for albums, the same one its website uses, and downloads the album you pick song by song into its own folder. "Download the album" from the player uses it too.

## Windows 0.1.2 · Albums

- Searching for an album finds albums now (the Albums results were empty). They come from YouTube Music's own search, with the year, and "get all" downloads the whole album into its own folder with track numbers.

## Windows 0.1.1

- Fixed: Mixtape for Windows could stop at start with "state not managed for field `state`". The windows now open only once everything they need is ready.

## Windows 0.1.0 · A fresh start

- Mixtape for Windows, rebuilt from scratch in Rust + Tauri: small (3 MB installer), fast, light on memory.
- The Cocoon look: your library on the left, the page in the middle, what's playing on the right, and the album-coloured wave along the bottom.
- Your music folders, with a log so later scans only read new or changed files.
- Spotify import (playlists, albums, songs) with auto-sync, using the same rules as Android 0.64.
- Search and download: type a song in the search bar and press Enter. Missing playlist songs have a "get" button, or get them all at once.
- Synced lyrics: click a line to jump there, or paste your own.
- Play counts, On repeat, Forgotten gems, Recently added, and your year so far.
- Desktop buddy, mini player, tray, media keys and the Windows media pop-up, start with Windows.

## 0.65

- You can now remove songs from any playlist, Spotify ones too: open the playlist, ⋮ › Edit, and tap the remove button on the song. It stays out when the playlist syncs again.
- "Update from Spotify" now says what changed ("2 added, 1 removed" or "up to date · 109 songs"), and always asks Spotify for a fresh copy of the list (Spotify's servers sometimes kept an old one for a while, so a removed song could stay).
- Opening a Spotify playlist checks it again after 10 minutes instead of 30.

## 0.64 · Better Spotify sync

- Songs you remove from a playlist on Spotify now disappear from it in Mixtape too, instead of staying behind as "missing".
- Songs you added to a Spotify playlist in Mixtape stay where you put them when it syncs (before, a sync could drop them).
- Songs you took out of a Spotify playlist in Mixtape stay out, even though they're still on Spotify.
- Opening a Spotify playlist checks it again if it hasn't been checked in the last half hour, so changes show up sooner (the daily check still runs too).

## 0.63

- Shared tapes: removed the "MIXTAPE" and "SIDE A · C-90" tags, so the cover shows clean.

## 0.62 · New share tapes

- Sharing a tape looks new. The grey cassette is gone; pick one of two looks (in the first-run setup, or Settings → sharing → shared tapes):
  - Cover card: the playlist's cover fills the card, with the title and details over a dark fade at the bottom.
  - Compact: the QR code sits beside the title with a small cover, and six songs are listed instead of three.
- Share tape and Save image use the look you picked.

## 0.61 · Frosted queue

- Queue: the shuffle and repeat buttons float over the list now, instead of sitting on a black bar. The songs scroll underneath and blur gradually towards the bottom, sharp higher up, frosted behind the buttons (Android 13 and newer; older phones get a soft dark fade instead).

## 0.60 · The wave follows you

- Fixed: the wave kept the old song's colours after skipping until you left the player. It now changes colour as soon as the next song starts, on every screen.
- In the player, scrolling down to "About the artist" lifts the wave with the seek bar, like the tide coming in, so the artist part sits on the coloured water. Scroll back up and it settles back where it was.

## 0.59 · Player opens from the mini player

- Tapping the mini player now grows it into the full player in one smooth move, like Apple Music: the card expands to fill the screen and the cover flies from the small spot up to the big one. Closing the player shrinks it back into the mini player. Works in every style with a mini player (on the RG Rotate and the Thor the player still slides up). Follows your Animations setting.

## 0.58 · Smoother tabs

- Switching tabs slides the pages sideways, like on an iPhone: the new tab comes in from the side it sits on in the tab bar, the old one drifts out and fades. In the Cocoon style the tab pill grows and fades across at the same time.
- Cocoon on phones: the playlists page is less crowded. Three bigger tiles a row with more space between them, a "playlists" heading, and Import from Spotify and New playlist side by side on their own row.
- Linked devices: the code screens are centred (on the RG Rotate they sat to the left), and the number pad is a bit shorter so it fits above the button bar.

## 0.57 · Cocoon on phones

- The Cocoon style now works on normal phones, made for touch (Settings → look → style → Cocoon):
  - The tabs sit in a floating bar at the bottom, where your thumb is, with a glass mini player right above it (cover, play / pause, next, and a thin progress line).
  - Each tab gets a big title at the top, with a button for linked devices.
  - Settings sections are a row of pills along the top instead of a list down the side.
  - No console button hints on a phone. They come back by themselves when you connect a controller (A / B / X / Y on the buttons, L / R on the tab bar). Settings → style → button hints: auto, always or never.
  - The RG Rotate and the Thor keep their console layout.
- The wave at the bottom of the Cocoon style now takes the colours of the cover that's playing, and moves: a very slow drift while paused, a little faster while music plays, rising and falling with the loud and quiet parts of the song. Settings → style: wave in album colours on or off, and wave movement: with the music, a slow drift only, or still. With animations turned off on the phone, the wave stays still.
- Mixtape's page moved to github.com/ABpowerMF/Mixtape. Old links and updates from older versions still work.

## 0.56 · Linked devices

- Linked devices (Settings → sharing → linked devices): link your phone with another Mixtape — an RG Rotate, a Thor, a second phone — and they stay in sync.
  - Link them once: one shows a 6-digit code (and a QR), the other types it or scans it. Both need Mixtape open on the same Wi-Fi.
  - They get the same playlists, albums and liked songs. Change a playlist on one and the other follows; if both changed it, nothing gets lost (it keeps the songs from both).
  - Songs the other device is missing get copied over: everything, only the playlists and albums you pick, or none (playlists only).
  - Plays on either device count on both, so stats and Wrapped show all your listening.
  - Syncs by itself whenever both are open on the same Wi-Fi (or tap sync now). Auto sync, plays, liked songs and the vault can each be turned off per device.
  - The vault stays on each device unless you turn on vault sync, and even then it only syncs while the vault is open on both.
  - Private: everything goes straight between your two devices, encrypted. No account and no cloud. The code is never sent over the network (both devices just prove they know it), runs out after 5 minutes, and changes after 3 wrong tries.
- New installs start with a short setup instead of the tour: your name, colours, style and font, download quality, player extras, and which music counts. Every choice shows right away. Run it again or watch the tour from Settings → about.
- Black & white is the new default look for new installs. If you were already on the green default, it stays green.
- Library cleanup uses less battery: it keeps a log of the files it already checked, and only opens new or changed files instead of the whole library every time.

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
