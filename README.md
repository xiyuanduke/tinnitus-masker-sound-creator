# tinnitus-masker-sound-creator
tinnitus masker sound creator(windows and android)
contents:
       1:Tinnitus Masker · Android Edition — User Guide
       2: Tinnitus Masker v1.1 — Windows User Guide


1:Tinnitus Masker · Android Edition — User Guide
==============================================
Contact：Xiyuan Fang,Duke by Fangxy@foxmail.com

Version 1.1 — fixes carried over from the Chinese build:
· Fixed a crash on launch (four volume value labels were never initialised).
· Fixed "looks like it is playing but there is no sound", after the audio thread had
  stopped, with no way to start it again.
· No exception when a foreground service is started from the background on Android 12+.
· Range clamping for stored volume, frequency and bandwidth values.

Same feature set as the desktop build: background noise, narrow-band tone and background
music can play at the same time, each with its own volume.


1. Installation
-----------------------------------------
1. Copy "TinnitusMasker_EN.apk" to your phone (USB cable, chat app, cloud drive...).
2. Open the apk on the phone and allow "install unknown apps" when asked
   (Settings → Apps → Special access → Install unknown apps → choose the app you are
   opening the apk with).
3. After installing, the "Tinnitus Masker" icon appears in the launcher.

Note: this apk is self-signed (it is not distributed through an app store), so the phone
may warn about an "unknown source" or an "unverified app" — confirm and continue. The app
does not access the network and collects no data.

The package name is com.fangxy.tinnitus.en, so it can be installed next to the Chinese
build (com.fangxy.tinnitus) on the same phone, with separate settings.


2. Screen and controls
-----------------------------------------
1. Background noise
   · White / Pink / Brown / Blue — tap to switch.
   · Tap "On" to start this layer; it becomes "Off" and stops it.

2. Narrow-band tone
   · Frequency 50-12000 Hz: drag the slider (logarithmic, better resolution at the low
     end) or type a number in the field. There are also -10 / -1 / +1 / +10 buttons.
   · Bandwidth 0-1200 Hz: 0 Hz is a pure sine; a wider bandwidth sounds closer to a
     "hissing" narrow-band noise. 0-20 Hz is usually enough to match the "width" of your
     tinnitus.
   · Tap "On" to start, "Off" to stop.

3. Background music
   · "Add tracks" picks audio from the phone (MP3 / WAV / FLAC and anything else the
     system can decode); multiple selection is supported. Tap a track in the list to
     play it.
   · Play / Pause, Stop, Next; repeat can be No loop or Loop one.
   · "Remove" deletes the selected track, "Clear list" empties the list.
   · Chosen tracks are remembered through a system file grant, so they are still there
     next time. If the original file was deleted or moved, playback reports that it
     cannot be played.

4. Footer
   · Master: overall output of all three layers.
   · Sleep timer: 15 / 30 / 45 / 60 / 90 / 120 minutes, then everything stops.
   · Stop all: one click mutes noise, tone and music together.

The top right of the screen shows "Playing / Stopped". Volume, noise type, tone frequency
and bandwidth, and the playlist are all remembered automatically.


3. Recommended use (same as the desktop build)
-----------------------------------------
1. Keep Master around 60%, start with background noise only and raise its volume from
   15-25% until it "just covers the tinnitus while speech is still clear". More is not
   better.
2. For a clear "eee" tinnitus: switch on the narrow-band tone, move the frequency slowly
   towards your pitch, fine-tune with ±1 and keep the bandwidth at 0 Hz. Set the tone
   volume slightly below the loudness of your tinnitus.
3. To relax, read or fall asleep, add background music at a barely audible level.
4. Set the sleep timer before sleeping, so it does not play all night.
5. Use it in sessions of 30-60 minutes, then rest. If the tinnitus suddenly gets worse,
   or comes with hearing loss or dizziness, see a doctor promptly. This tool is an aid
   for relieving discomfort, not a medical device.


4. FAQ
-----------------------------------------
Q: I tapped On but nothing is heard.
   Check that the phone is not muted or in Do Not Disturb and that media volume is up;
   make sure you are not silently routed to headphones. Some phones restrict background
   playback in battery-saver mode — add this app to the battery optimisation whitelist.

Q: Does it keep playing when the screen locks or I switch apps?
   While playing it runs as a foreground service with a notification, so it normally
   keeps playing with the screen off. If your vendor's system kills apps aggressively,
   "lock" this app in the recent-tasks screen.

Q: Why is there a "playing" notification?
   Android requires it for apps that play sound in the background, to show that the app
   is using battery. Tapping it returns to the app.

Q: Music fights with another player.
   This tool never lowers other apps' volume, so two players at once will simply mix.
   Pause the other player.

Q: Can it be installed on a tablet?
   Yes, the layout adapts; in landscape the cards stack in a single scrollable column.


5. Files and technical notes
-----------------------------------------
TinnitusMasker_EN.apk       installer (about 33 KB, no third-party libraries)
android\src_en\...          source (Java, plain Android APIs)
android\build_en.ps1        rebuild script (JDK 17 + build-tools 34 + platform 34)
android\test\DspTest.java   offline self-test of the noise/tone generators

Technical points:
· One AudioTrack at 48 kHz / stereo / 1024 frames per block synthesises noise and tone on
  a background thread and mixes them in real time.
· Noise is RMS-normalised, so white / pink / brown / blue are roughly equally loud.
· A tone bandwidth below 3 Hz is a pure sine; from 3 Hz upwards up to 32 sine components
  fill the band with continuous phase.
· Music is played by the system MediaPlayer separately, so all three layers have
  independent volume.
· Supports Android 6.0 (API 23) and later.

May your ears feel better.



2: Tinnitus Masker v1.1 — Windows User Guide
=========================================
Contact：Xiyuan Fang,Duke by Fangxy@foxmail.com

A portable Windows tool for people with tinnitus. It can play three independent sound
layers at the same time, each with its own volume: background noise, a narrow-band tone,
and background music.

Double-click "TinnitusMasker_EN.exe" to run. The first start takes about 3-5 seconds
(the single file unpacks itself into a temporary folder). No administrator rights, no
registry writes, no network access, nothing is uploaded.


1. The three sound layers
-----------------------------------------
Background noise (top left)
  · White — even energy across the spectrum, the most common masker; sounds like a
    steady "sss".
  · Pink  — richer low end, close to rain or wind; gentler for long sessions.
  · Brown — a low-frequency rumble; suits low-pitched tinnitus or a quiet room.
  · Blue  — brighter and crisper; suits high-pitched tinnitus, so keep the volume low.
  The On/Off button at the top right of the card enables or mutes this layer.

Narrow-band tone (left, below)
  · Frequency: 50-12000 Hz. Type a number into the box and press Enter, or nudge it with
    -10 / -1 / +1 / +10. Values outside the range are clamped to 50 or 12000 Hz. The
    slider is logarithmic, so the low end is easier to fine-tune.
  · Bandwidth: 0 Hz is a pure sine. A wider bandwidth sounds closer to a "hissing"
    narrow-band noise; use it to match the width of your tinnitus. Keep 0 Hz when you
    want to match a pure pitch.
  · Volume: independent for this layer.

Background music (right)
  · "Add tracks" lets you pick several files at once (MP3 / WAV / FLAC / OGG / M4A).
  · Double-click a track to play it; Play / Pause, Stop and Next behave as expected.
    After Stop, Play restarts from the beginning; removing the track that is playing
    stops it too.
  · Repeat mode: No loop (stop after this track), Loop one, Loop all.
  · Volume: independent; it does not affect the noise or the tone.
  · The list and the volumes are remembered for the next run.

Footer
  · Master: overall output of all three layers.
  · Sleep timer: 15 / 30 / 45 / 60 / 90 / 120 minutes, then everything stops.
  · Stop all: one click mutes all three layers.


2. Recommended settings
-----------------------------------------
1. Leave Master around 60%. Start with background noise only, from 15-25% volume, and
   increase until it "just covers the tinnitus while other people's speech is still
   clear". More is not better.
2. If your tinnitus is a clear "eee" tone: switch on the narrow-band tone and move the
   frequency slowly towards the pitch you hear, using ±1 to land on the closest point.
   Keep the bandwidth at 0 Hz, and set the tone volume a little below the loudness of
   your tinnitus.
3. To relax, read or fall asleep, add background music at a barely audible level.
4. Set the sleep timer before going to bed, so it does not play all night.


3. Cautions
-----------------------------------------
· Use it in sessions of 30-60 minutes, then take a break; do not bombard your ears with
  loud sound for long periods.
· If the tinnitus suddenly gets worse, or you notice hearing loss, dizziness, or a
  blocked/painful ear, see a doctor promptly instead of relying on this tool.
· This tool is an aid for relieving discomfort. It is not a medical device and cannot
  replace diagnosis or treatment.
· Sound is played on your own computer only; nothing is recorded or uploaded.


4. FAQ
-----------------------------------------
Q: I pressed On but nothing is heard.
   Check the system volume and the output device (speaker icon in the taskbar), and that
   headphones are properly plugged in. The top right of the window should read
   "Audio ready · 48 kHz / stereo". If it shows a device error, another program is
   probably holding the speakers in exclusive mode — close it and restart this tool.

Q: Windows says "Windows protected your PC" (SmartScreen).
   That is the usual warning for a program without a digital signature. Click
   "More info" then "Run anyway". The program works fully offline and only reads and
   writes its own settings file.

Q: Music does not play, or a decoding error appears.
   Usually an unsupported or damaged file — try MP3 or WAV. DRM-protected files are not
   supported. "File no longer exists" means the track was moved or deleted; add it again.
   Version 1.1 fixed the "UI says playing but there is no sound" problem (stop then
   replay, remove then re-add, pause then resume all reopen the decoder properly).

Q: The text is too small or too large.
   This build already uses 1.5x the original font size. If it still does not suit you,
   change Windows "Settings → System → Display → Scale"; the program follows the DPI.

Q: Where are my settings stored?
   %APPDATA%\TinnitusMasker\settings.json  (playlist, volumes, noise type, tone
   frequency and bandwidth). On/Off states are not restored, so it never starts making
   sound by itself. This file is shared with the Chinese build, so both versions keep
   the same preferences.

Q: Can I modify it or rebuild it?
   Source: src\tinnitus_masker_en.py (this build) and src\tinnitus_masker.py (Chinese
   build), pure Python + numpy + sounddevice + miniaudio.
   Audio self-test:
     python tinnitus_masker.py --selftest --mp3 yourfile.mp3 --log out.txt
   Rebuild:
     python -m PyInstaller --onefile --windowed --name TinnitusMasker_EN ^
         --icon src\app.ico --add-data "src\app.ico;." --hidden-import _miniaudio ^
         src\tinnitus_masker_en.py


5. Files
-----------------------------------------
TinnitusMasker_EN.exe     main program (about 24 MB, single file, no installation)
User-Guide-Windows-EN.txt this file
src\tinnitus_masker_en.py English-build source
src\tinnitus_masker.py    Chinese-build source
src\app.ico               application icon

May your ears feel better.

— Contact：Xiyuan Fang,Duke by Fangxy@foxmail.com

