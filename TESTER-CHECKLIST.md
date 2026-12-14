# Short Windows tester checklist

Use media you own or have permission to download. Testing is voluntary; a short written
report is enough. These are checks to perform, not claims that every device or source has
passed them.

## Setup and updates

- [ ] Install the setup EXE on a supported Windows computer; record Windows and Pullio
      versions.
- [ ] Launch from the Start menu and confirm the app shows the expected version.
- [ ] If updating an older installation, check that previous saved files remain
      accessible.
- [ ] Check updates: confirm an available stable update asks before downloading and
      launching setup, or that the current version is reported appropriately.

## Media and controls

- [ ] Paste a permitted public link and select **Pull**; record whether media appears or a
      clear error is shown.
- [ ] Try the source types you actually use: YouTube, Instagram, Facebook, X/Twitter, Pinterest video Pins or
      public Snapchat Stories. Record which types and individual examples were checked; do
      not assume the rest passed.
- [ ] For Pinterest, try a permitted full Pin URL and its pin.it share link; boards,
      profiles, image Pins and HLS-only videos are outside this video feature.
- [ ] For a collection, check item count/order and try an individual save plus **Download
      all**.
- [ ] For Snapchat videos, check supplied posters and available fallback previews. Record
      missing previews separately from save failures. Desktop preview work can be
      cancelled while downloading.
- [ ] Open a downloaded video in a player and check picture and audible sound against the
      source. For Facebook, report either a playable file or the exact visible audio/track
      failure.
- [ ] Verify progress and **Stop** behavior, then locate the output with **Open downloads
      folder**.

## Network recovery

- [ ] If convenient, interrupt a permitted direct transfer and reconnect. Record whether
      it retried, resumed or restarted.
- [ ] If retries run out, try **Download** again within 24 hours. Record whether the
      source still supports safe continuation.
- [ ] If testing reopening, pull the same post again and retry; a changed signed URL or
      resource can require a new transfer.

Recovery is conditional and bounded. Stopping a transfer removes its checkpoint; yt-dlp
merge/staging jobs are not restored after exit. Do not treat a safe restart as corruption
or promise continuation for every source.

Report failures through
[the issue forms](https://github.com/arham-rumi/pullio-windows-releases/issues/new/choose).
Include app/Windows versions and a short reproduction; omit credentials, signed media
URLs, private paths and unrelated screenshots. See [support](SUPPORT.md) and
[privacy](PRIVACY.md).
