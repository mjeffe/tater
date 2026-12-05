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

   Create two scripts in ~/bin/ (ensure ~/bin is in PATH). The agent
   should discover the current output names with xrandr, sink names
   with wpctl, and the display geometry, then write scripts that match.

   tv-on.sh intent: enable the external HDMI display above the internal
   display, keep the internal display as primary, switch the default
   audio sink to HDMI, and move all windows to the internal display.

   tv-off.sh intent: move all windows to the internal display, disable
   the external HDMI output, and switch the default audio sink back to
   the internal speaker.

   Reference commands:

       xrandr                         # discover output names and sizes
       wpctl status | grep -i sink    # discover audio sink names
       wmctrl -l                      # list windows
       wmctrl -i -r ID -e 0,X,Y,-1,-1 # move window to coords

   Make both scripts executable:

       chmod +x ~/bin/tv-on.sh ~/bin/tv-off.sh

   The installed scripts on this machine use these discovered values:
   internal display eDP-1 (1366x768), external HDMI-2 (1920x1080),
   sink names from PipeWire. These will differ on other hardware.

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
