# Privacy and local storage

Updated December 14, 2026. This describes **Pullio for Windows 7.5.1, 7.5.2 and 7.6.0**, not the Android
app, website or Telegram bot.

## Where requests go

The Windows app resolves links and downloads media on your computer. It does not use the
Pullio server API to resolve or relay desktop downloads, and does not store per-user
transfer progress on a Pullio server.

Selecting **Pull** contacts the relevant source services. Downloads and supplied previews
contact the returned media/image hosts. Those services receive normal request information,
including your IP address and the requested resource, under their own policies.

Some public-link flows use third-party resolvers: Instagram fallback can submit its public
page URL to **Snapinta (`snapinta.app`)** or **IGSaver (`igsaver.io`)**; X/Twitter
attachment checks contact **FxTwitter (`api.fxtwitter.com`)** or **VxTwitter
(`api.vxtwitter.com`)** using the post identifier. This is external processing of the
link/post request. A provider may be unavailable or change its behavior.

Pinterest video Pin and pin.it lookups use Pinterest and its native media CDN.
That flow does not use the optional `PULLIO_COOKIES_FILE` input.

**Check updates** contacts GitHub for the latest stable release. After confirmation,
installer downloads use GitHub's release storage. Website, Telegram and optional support
links open in your browser when selected; browser and destination-site policies apply.

## Local data

| Data                       | Location and handling                                                                                                                                                                                                                     |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Saved media                | Your user's `Downloads/Pullio` folder and collection subfolders. Files remain until you remove them.                                                                                                                                      |
| Direct-download recovery   | `%LOCALAPPDATA%\Pullio\download-recovery`. Partial media bytes and bounded metadata are eligible for reuse for up to 24 hours. Expired recognized cache files are cleaned when another direct transfer starts, not by a background timer. |
| Verified update installers | `%LOCALAPPDATA%\Pullio\Updates`. Interrupted or mismatched update attempts are discarded; verified installers can remain cached.                                                                                                          |
| Snapchat fallback previews | Bounded media reads and a private temporary preview file, removed after the decoding attempt. The generated preview is not a Gallery/library save.                                                                                        |

Recovery metadata contains hashes, file validators, size/type information and relevant
response dates. It does not persist the raw signed media URL, request cookies or request
headers. A stopped direct transfer removes its current checkpoint; completed saves are
separate from that cache.

Close Pullio before manually removing its recovery or update cache. Uninstalling the
program does not automatically remove your saved media, and caches can remain. Windows and
third-party services can maintain their own independent records.

## Clipboard and optional cookies

**Paste** reads clipboard text to populate the link field. Selecting **Pull** submits the
media-link request; this is not a bulk clipboard upload.

Advanced users may configure their own Netscape cookie file through `PULLIO_COOKIES_FILE`.
Source requests may then use that file. Pullio does not automatically collect browser
cookies, and configuring a file does not guarantee access or bypass source restrictions.
That user-managed file remains separate from the recovery cache and its cleanup. Keep
cookie contents and credentials out of support reports.

## Feedback

The app does not automatically submit GitHub issues. Reports you choose to submit to this
repository are public. Share a short description, version and relevant visible error;
remove personal paths, cookies, tokens and signed download URLs. A public source-post link
is optional. See [support](SUPPORT.md).
