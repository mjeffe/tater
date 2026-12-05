# Playbook 05: Browser

Goal: a usable web browser on the N3060. Firefox ESR is installed and
configured so the weak CPU is not wasted on ads, trackers, and software
video decode.

## Current State

- Firefox ESR 153.7.0 from the Debian package firefox-esr.
- Compositing uses WebRender.
- VA-API is enabled (media.ffmpeg.vaapi.enabled = true, manually created
  as a boolean pref since it was not present by default).
- VA-API is available (Intel i965 driver) for H.264 and HEVC Main decode.
- uBlock Origin extension installed (manual, from addons.mozilla.org).
- enhanced-h264ify extension installed (manual), configured to block VP9
  and AV1, allow H.264. Verified: YouTube Stats for nerds shows avc1 codec.
- Google Widevine CDM installed (prompted on first Hulu visit).
  YouTube, Hulu, and Netflix confirmed working. CPU ~20-30% during
  1080p playback with VA-API hardware decode.

## Why This Matters

- The N3060 is very weak. Ad and tracking scripts are the heaviest
  JavaScript a page runs. Blocking them is the single biggest speed win.
- The GPU cannot hardware-decode VP9 or AV1. YouTube serves those by
  default, so video falls back to software decode and the CPU pegs.
  Forcing H.264 lets the GPU do the work.

## Steps

1. Install Firefox ESR. bootstrap.sh already does this; the line is kept
   here for completeness.

   Reference:
       sudo apt install -y firefox-esr

2. Install uBlock Origin from addons.mozilla.org.
   - Search for "uBlock Origin" and install the one by Raymond Hill.
   - Do not install the fork called "uBlock" with no Origin. It is
     abandoned.

3. Install enhanced-h264ify from addons.mozilla.org.
   - Open its options and block VP9 and AV1.
   - Leave H.264 allowed.
   - This affects YouTube only.

4. Confirm hardware video decode is available.

   Reference:
       vainfo

   - Expect H264 profiles and HEVCMain in the output.
   - Expect no VP9 and no HEVCMain10. That is correct for this GPU.

5. Confirm Firefox compositing.

   Reference:
       about:support

   - The Compositing row should say WebRender.

6. If video still pegs the CPU after the extensions, check the VA-API
   preference in about:config.

       media.ffmpeg.vaapi.enabled = true

## Desired State

- Package firefox-esr: installed.
- VA-API: vainfo lists H264 and HEVCMain profiles, and does not list VP9.
- Firefox compositing: WebRender.
  Check: about:support, Compositing row
- Extension uBlock Origin: installed (manual, not a Debian package).
- Extension enhanced-h264ify: installed, with VP9 and AV1 blocked.
- Preference media.ffmpeg.vaapi.enabled: true.
  Check: about:config
- CPU use stays low while playing a 1080p YouTube video.

## Gotchas

- Streaming services (Netflix, Hulu, etc.) need the Google Widevine CDM
  for DRM playback. Firefox prompts to install it the first time a
  protected site is opened. It is a one-click install and auto-updates.
- The two extensions are the only browser configuration that is not
  captured by a Debian package. On a fresh machine they must be
  reinstalled, or the Firefox profile restored from backup.
- Firefox ESR lags the regular release on web features. A few sites or
  extensions may want a newer Firefox. Prefer keeping firefox-esr unless
  something actually breaks.
