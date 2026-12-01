# tinnitus-masker-sound-creator
tinnitus masker sound creator(windows and android)

Tinnitus Masker · Android Edition — User Guide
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

— Contact：Xiyuan Fang,Duke by Fangxy@foxmail.com
