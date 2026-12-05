# Playbook 04: Media

Goal: play local video and audio from an external USB drive using VA-API
hardware video decode, with sound routed to the TV (HDMI) or the stereo
(headphone jack).

## Current State

- VLC 3.0.24 and mpv 0.40.0 are installed.
- VA-API is available via the Intel i965 driver. Hardware decode works
  for H.264 (all profiles), HEVC Main, MPEG-2, VC-1, VP8, and JPEG.
  There is no VP9 and no HEVC Main10 decode.
- /mnt/media exists and is owned by mjeffe:mjeffe. No external USB
  drive is configured yet --- the fstab entry and mount are pending
  the drive being connected.
- ~/.config/mpv/mpv.conf contains hwdec=vaapi.
- PipeWire is the sound server. Card 0 is HDMI audio (to the TV). Card 1
  is the chtrt5650 codec (headphone jack to the stereo).
- wmctrl is installed for window management during display toggles.
- ~/bin/tv-on.sh and ~/bin/tv-off.sh handle HDMI display and audio
  switching. tv-on places the internal display below the TV and routes
  audio to HDMI. tv-off disables HDMI, routes audio back to the
  internal speaker, and moves windows to the laptop screen.

## Steps

1. Create the media mount point.

   Reference:

       sudo mkdir -p /mnt/media
       sudo chown mjeffe:mjeffe /mnt/media

2. Mount the external USB drive.

   This step is per-drive and manual. Connect the drive, find its UUID,
   and add an fstab entry. Reference:

       lsblk -f

       UUID=<your-drive-uuid> /mnt/media ext4 defaults,noatime 0 2

   Then:

       sudo systemctl daemon-reload
       sudo mount /mnt/media

   Use the UUID, not a device path like /dev/sdb1, because device names
   can change between boots.

3. Enable VA-API in mpv.

   Reference, for a one-off test:

       mpv --hwdec=vaapi /mnt/media/movie.mkv

   For a persistent default, create ~/.config/mpv/mpv.conf with:

       hwdec=vaapi

4. Route audio.

   - Movies on the TV: video over HDMI, audio on card 0 (HDMI).
   - Music on the stereo: audio on card 1 (chtrt5650, headphone jack).

   Use pavucontrol-qt (LXQt volume control) to pick the output per app.
   PipeWire keeps the routing simple.

5. Display and audio toggling.

   Install wmctrl for window management when toggling the TV:

       sudo apt install -y wmctrl

   Create ~/bin/tv-on.sh (enables TV above laptop, switches audio to
   HDMI, moves windows to laptop screen):

       #!/bin/bash
       set -e
       xrandr --output HDMI-2 --auto --above eDP-1 --output eDP-1 --primary
       wmctrl -l | awk '{print $1}' | while read id; do
         wmctrl -i -r "$id" -e 0,0,1080,-1,-1
       done
       HDMI_SINK=$(wpctl status | grep -oP '\d+(?=\. Built-in Audio Digital Stereo \(HDMI\))')
       [ -n "$HDMI_SINK" ] && wpctl set-default "$HDMI_SINK"

   Create ~/bin/tv-off.sh (moves windows to laptop, disables TV,
   switches audio back to internal speaker):

       #!/bin/bash
       set -e
       wmctrl -l | awk '{print $1}' | while read id; do
         wmctrl -i -r "$id" -e 0,0,0,-1,-1
       done
       xrandr --output HDMI-2 --off --output eDP-1 --auto
       SPEAKER_SINK=$(wpctl status | grep -oP '\d+(?=\. Built-in Audio Speaker)')
       [ -n "$SPEAKER_SINK" ] && wpctl set-default "$SPEAKER_SINK"

   Make both executable:

       chmod +x ~/bin/tv-on.sh ~/bin/tv-off.sh

   Ensure ~/bin is in PATH (add to ~/.bashrc if needed).

## Desired State

- Directory /mnt/media: exists and is owned by mjeffe.
  Check: ls -ld /mnt/media
- /etc/fstab: has an entry mounting the media drive UUID at /mnt/media
  with ext4 and noatime.
  Check: grep media /etc/fstab
- Mount /mnt/media: mounted.
  Check: findmnt /mnt/media
- VA-API: vainfo lists H264 and HEVCMain profiles, and does not list VP9.
- mpv config ~/.config/mpv/mpv.conf: contains hwdec=vaapi.
  Check: grep hwdec ~/.config/mpv/mpv.conf
- Package wmctrl: installed.
- Scripts ~/bin/tv-on.sh and ~/bin/tv-off.sh: exist, executable, and
  correctly position the TV above the laptop with audio switching.
- Audio: sound reaches the TV (HDMI) for movies and the stereo
  (headphone jack) for music.

## Gotchas

- 10-bit HEVC (Main10) and VP9 will software-decode and are too slow for
  1080p on this CPU. Prefer H.264 or 8-bit HEVC Main files.
- Media files live on the external USB drive, never on the eMMC.
- The chtrt5650 audio codec is finicky on Chromebooks. If the headphone
  output is silent, it may need UCM or kernel quirk tweaks.
- If the USB drive is not present at boot, the fstab entry should not
  hang the boot. Consider the nofail option for removable media.
