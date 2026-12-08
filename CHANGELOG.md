# What's new in Localify

## 1.0.1 — polish

- **iPhone and iPad playback is rebuilt** to keep playing when you lock the phone or switch apps, without the stutter and looping. The lock screen shows previous and next song. The equalizer, leveling, crossfade and reverb can't run while an iPhone is locked, so there they're off until you turn on **Settings → Audio → Sound Effects**. With it on, they switch off when you lock the phone or leave Localify and come back with your first tap.
- **Send songs with a code, no account.** In **Settings → Account & Transfer**, press **Show a Code** on one device and type it on the other. Songs go straight across, both ways. A song's **⋯** menu has **Send to Another Device**, and **Share or AirDrop** where the device supports it.
- **Song Lab listens to you.** It first asks what your music is like (artists, kind of music, how folders and files are named) and uses that for every lookup. Then each song has its own thread: answer its question, or give a clue like "Time by Hans Zimmer" or "from Interstellar" and pick from what it finds. Open one for any song with **⋯ → Ask Song Lab**, or choose **Edit by Hand**.
- Song Lab asks about the artist when only a song's title matched online, instead of filling in a guess.
- **Check for New Songs in Firefox and Safari.** These browsers can't look inside your folders by themselves, so songs you copy into a folder later didn't show up. Click the folder (or its ↻ button) in **Your Library → Folders**, or pick **Check for New Songs** in the library menu, and choose the same folder again: new songs join All Tracks, songs you deleted from the folder leave, and the rest keep their likes and playlists.
- **Refresh buttons for new songs**: one beside Load Folder above All Tracks checks every folder, and each folder in **Your Library → Folders** has its own. They spin while they look, then show a tick. In Chrome and Edge they look through your folders right away (Localify also keeps checking by itself); in Firefox and Safari they ask you to pick the folder again. On phones and tablets a folder's buttons are always shown.
- **New songs land in Song Lab.** When songs turn up in a folder you already have (while Localify is open, or added while it was closed), you get "2 new songs added to …" with **See in Song Lab**, the folder's refresh icon gets a small dot, and Song Lab lights up. Song Lab lists the new songs with what each still needs (a question to answer, an artist to fill in) and buttons to Tidy them, answer questions or play them.
- **Song Log in Song Lab**: a running list of songs added, songs gone from your folders, and changes made to songs (Tidy, filled-in details, audio edits), with the date and time of each. Clear it from the bottom of the list.
- **Settings in a better order**: General first, then Appearance, Audio, Your Data and Account & Transfer. Sleep Timer now sits in General, and Reset All Settings sits at the end of Your Data.
- **A tidier build line** at the bottom of Settings: when the app was updated and when it last checked now share one short line, and on phones the Check button is a round icon.
- **Account & Transfer looks cleaner**: text boxes and menus match the rest of Settings, with a clear focus ring, and your devices sit in their own small cards.
- **Tidy Settings and Lyrics Settings in Song Lab** are now cards with an icon that open smoothly, like the actions above them.
- The speed and reverb sliders show notches again, and the accent colours sit in the middle of their row.
- Your browser's own "Install app" offer is no longer hidden.
- **Send songs from your phone to your PC.** Make a free account (email and password) in **Settings → Account & Transfer**, sign in on both, and send MP3s straight across, or to your private inbox when the other device is off. Accounts are optional.
- **Open in Audacity is gone**, along with **Settings → Integrations** and its Windows helper. To edit a song in Audacity, open the file there directly (File → Open, or drag it in).
- **Albums and Artists show real albums only.** Songs with no album (or one called Unknown, Local Files or a folder name) and one-song albums now share one **Singles** card. Remixes, edits and extended mixes join the original song's album with a "+1 version" badge instead of making albums of their own. Featured and joint artists (feat., x, &) count toward each artist, Beyonce and Beyoncé are one artist, artists are ranked by song count, and one-song artists sit in a compact **More Artists** list. Your songs' tags are not changed.
- **Albums and Artists look like your music.** Albums without a cover get a sleeve with their name printed on it, Singles shows a mosaic of the artists inside it, each artist gets their own colour, and More Artists shows each artist's song instead of "1 song". Badges say "+1 remix" or "+1 edit", an album with a remix says "3 songs + 1 remix", and an artist's remixes now sit right after the original. Covers that load late no longer hide behind the placeholder.
- A song that won't play now shows one message instead of two. Songs that fail back to back share a single message, and if nothing in the queue can play, the player stops instead of skipping round forever.
- **Now Playing is first in the side bar**, and its screen is new: big cover art, then title, then artist, with a soft glow that moves with the bass.
- **Shuffle picks the whole order up front.** Up Next shows exactly what will play, and the same order comes back after a reload.
- **Edit Up Next**: drag the grip to reorder (mouse or touch) or press Alt + ↑ / ↓. Each song has Play Now, Play Next, Move to End and Remove, with Undo.
- **View Full Queue** shows what you played, what's playing, everything coming up with a song count and length, and with Repeat All the next pass too.
- **Reshuffle** mixes up the songs still to come without stopping the one that's playing.
- **Alarm settings live in the Lock-In Timer now**: open **Alarm Settings** at the bottom of the timer to pick the sound and set the volumes, instead of going to Settings.
- **Friendlier messages**: the little messages at the bottom are now cards with a tick, an info mark or a warning sign, a thin line showing how long they'll stay, and they stack neatly when several arrive at once.
- **Saved copies tell you when there's an update.** If you open Localify from a file on your computer, it checks once a day and offers the new version. Turn it off in **Settings → App**.
- **Settings are easier to scan**: each section sits in its own panel, the short line under each setting is softer, and switches line up with their names.
- **Your songs come back after a reload or an update.** The browser asks again before Localify may open your folders; now one click anywhere asks for all of them at once, and every folder's songs return to All Tracks.
- Folders you **drag onto the page** are now remembered after a reload too, like ones opened with **Load Folder**. 
- **The player feels more alive**: songs without a cover get their own full colour tile and tint the screen to match, artists show their initials, cards lift and rows dip when you press them, a new song slides its name in, songs you add to Up Next slide into place, and the same message twice nudges the first one instead of stacking a copy.
- **Songs named "Artist - Title" no longer come in back to front.** Without tags, the file name is read in the order set under **Settings → Names Like "A - B" Are Usually** (Artist - Title unless you change it), so files Localify renamed read back the right way round.
- **Firefox and Safari keep your songs after a reload.** They can't reopen folders, so Localify saves its own copy of your songs in the browser and loads them from there. Single songs added with **Add Files** are kept the same way in every browser.
- **Extended cuts, remixes and YouTube uploads keep their own names.** When Localify looks a song up online, it now checks that the match is about as long as your file and is the same kind of version (extended, remix, live, slowed and so on). A different version can still confirm the artist, but its title, album, year and cover are no longer copied onto your song, so two versions of a song no longer show the same name. Songs filled in before this are looked up again once.
- **Pick up where you left off**: after a reload, the song you were playing is ready at the same spot, with your Up Next order (including songs you queued) and the list it came from.
- **Fine-tune the speed with arrows**: in the speed and sound menu, the single arrows change the speed by 0.05x and the double arrows by 0.1x.
- **A cleaner speed and sound menu**: speed and sound now sit in their own sections, and reverb is a slider (0 to 100%) instead of an on/off switch. The Nightcore, Daycore and Slowed + reverb buttons are gone: set the speed and reverb yourself. Each setting has a short line saying what it does.
- **Buttons feel like real keys**: every button now shares one look, with a solid edge and a small press when you click. Labels stay on one line, even on phones, and a clear ring shows which button the keyboard is on.
- **Clearer choice buttons in Settings**: Mode, Equalizer, Sleep Timer and tag order now sit in a soft recessed strip instead of a black one, and the option you picked lifts up in your accent color. Long lists like the equalizer presets fill their rows evenly.
- Buttons, menus, settings and headings use title case ("Load Folder", "Shuffle Play", "Speed and Sound", "Liked Songs").
- Notices now have a short title, an icon and a line of detail.
- **All Tracks shows each song's folder** (its name and icon) next to the artist.
- **Pick many songs at once**: <kbd>Ctrl</kbd>+<kbd>A</kbd>, <kbd>Ctrl</kbd>+click and <kbd>Shift</kbd>+click, then play, queue, like, add to a playlist or remove them together from the bar at the bottom. New keys in the song list: <kbd>Q</kbd> (add to queue), <kbd>Shift</kbd>+<kbd>Q</kbd> (play next), <kbd>Delete</kbd> and <kbd>Esc</kbd>.
- **Your own pictures and icons** for playlists and folders: upload a picture (it's cropped square), or type or paste any emoji.
- The *Auto* and *?* tags on songs are gone. Hover a song to see a small dot instead, or open its **⋯** menu to answer a question or see what Localify filled in.
- **Breadboard player**: build your own ESP32 music player with a colour screen or a character LCD, and fill its microSD card from **Settings → Your Data → Export to SD Card**. The export copies your playlists and their MP3/WAV songs, and skips songs already on the card. See the [breadboard guide](docs/BREADBOARD.md).
- **Playlists**: make your own, with a name, icon and color. Add songs from a song's **⋯** menu (**Add to Playlist**). Liked Songs now sits at the top of the new **Playlists** area in the sidebar. Playlists are kept after reloads, per profile and in backups.
- Name your folders: when you add a folder, give it your own name, icon and color. It's remembered after reloads, kept in backups, and you can change it any time from **Your Folders** in the sidebar.
- Localify now asks the browser to keep its data, so a full device doesn't quietly clear your settings, likes and folders. **Settings → Your Data** shows whether it said yes.
- Cleaner settings: sliders now fill with your accent color as you drag them, and the equalizer and sleep timer choices sit in a tidy grid.
- The song count and total time in the sidebar are now two small cards.
- Compact rows are slimmer: one line per song with the artist next to the title. On phones the title gets the whole line.

## 1.0.0 — first public release

**Playing music**
- Play the music on your own device from a folder or single files. Nothing is uploaded.
- All Tracks, Liked Songs, Albums, Artists and Unsorted views, plus search.
- Full-screen visualizer, equalizer presets, volume leveling, crossfade and a sleep timer.
- Speed control with Nightcore, Daycore and Slowed + reverb presets.

**Lyrics**
- Synced lyrics that highlight as the song plays; tap a line to jump there.
- Uses `.lrc` files and lyrics in your tags first, then LRCLIB online. Saved for offline use.

**Tidy Names & Tags**
- New songs get their title, artist, album, year, genre and cover filled in automatically when online.
- Songs added offline wait in **Unsorted** and are filled in once you're back online.
- When it isn't sure, Localify asks you a few quick questions instead of guessing.
- Optional: identify songs by their sound with your own free AcoustID key.
- A small AI model that runs on your own computer helps clean up messy names.

**Focus**
- Lock-in focus timer with built-in alarm sounds or your own.

**Editing**
- Built-in audio editor: trim, cut, fade, normalize, speed, EQ and more.
- On Windows, send a song to Audacity in one click.

**Your stuff**
- Profiles for everyone who shares the device, each with their own likes and settings.
- Backups you can move to another device. Songs are never included.
- Dark, Light or System mode and your own accent color.

**Everywhere**
- Install it as an app on Windows, Mac, Android and iPhone. Works offline.
- Works on phones and big screens alike.
