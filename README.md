# Streaming Studio 0.3.7

**Windows 10 and 11 · x64 · Preview 1**

Stop streaming, recording and virtual camera output. Go to **Settings → Updates → Check for updates**, then choose **Download update → Install and restart**. Windows may ask you to confirm this unsigned preview.

### Check your microphone

Studio now starts with the microphone off until you select one in **Settings → Audio**. Pick your headset or microphone by name. If it disconnects, Studio leaves that input silent. Check the input in Discord’s **Voice & Video** settings separately.

### Share sound with Discord

OBS Virtual Camera carries video only. For a video with sound, share just the player window in Discord and leave Studio’s Discord audio off.

To mix selected audio alongside the virtual camera, use an installed VB-CABLE or VoiceMeeter device. Start listening in **Per app** mode and start the virtual camera. Open **Settings → Audio → Discord audio**, choose the cable’s playback end, select your sources and start the feed. Set Discord’s input to the corresponding recording end. Use headphones for playback and avoid sharing the same sound twice.

The call has independent levels and a stop button. Stream mutes do not mute the call. Studio blocks recognized Discord channels, desktop capture and replay from the call feed. Use a separate player if you take calls in a browser, since tabs can share an audio channel. Stopping the virtual camera also stops the call feed.

This repository contains Windows installers and release information only.
