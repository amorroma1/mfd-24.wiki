# Frequently asked questions

Short answers. The long ones are in the repository, and each answer links to where.

### Which watches does it run on?

Wear OS 3 and 4 (API 30–33), round screens. It is built and worn on a TicWatch Pro 3 Ultra
(Wear OS 3.5); Wear OS 4 has been exercised on the emulator only. Wear OS 5 and newer refuse
AndroidX watch faces unless the maker keeps them enabled.
→ [Compatibility](https://github.com/amorroma1/mfd-24#compatibility)

### My watch runs Wear OS 5. Will it ever work?

Only if your watch's maker has kept legacy watch faces switched on (`config_support_legacy_watch_faces`).
There is no port to make: the Watch Face Format that replaces this kind of face is XML without
code, and a dead-man's monitor, a METAR fetch or a site lock cannot be written in it. If you try
it on a Wear OS 5 watch, please say what happened in
[Discussions](https://github.com/amorroma1/mfd-24/discussions) — reports either way are useful.
→ [Compatibility](https://github.com/amorroma1/mfd-24#compatibility)

### Why is it not on Google Play?

Play has accepted only the Watch Face Format since January 2026, and a dead-man's monitor should
not be an impulse install anyway. An APK with its SHA-256 in the release notes is easier to
verify than a listing.
→ [Why MFD-24 is not on Google Play](https://github.com/amorroma1/mfd-24/blob/main/docs/INSTALL.md#why-mfd-24-is-not-on-google-play)

### How do I install it without a computer?

A phone can do the same ADB handshake: Wear Installer 2 or Bugjaeger, both walked through step
by step. → [Route 1 — a phone and nothing else](https://github.com/amorroma1/mfd-24/blob/main/docs/INSTALL.md#route-1--a-phone-and-nothing-else-wear-installer-2)

### Can the watch update itself?

No. It checks GitHub once a day, off duty, and tells you once per release; Wear OS does not let
an app install an app. `ABOUT → RELEASES` shows the release page as a QR code, and the install
stays `adb install -r`. → [Updating](https://github.com/amorroma1/mfd-24/blob/main/docs/INSTALL.md#updating)

### My settings went back to defaults after an update.

Expected on any release that adds or removes a setting: the platform invalidates the stored
style. A running watch and the incident log survive.
→ [Reading the dial when something is missing](https://github.com/amorroma1/mfd-24/blob/main/docs/DESIGN.md#reading-the-dial-when-something-is-missing)

### Is it a medical device? Can I rely on the vigilance monitor?

No. MFD-24 is not a medical device, is not certified as a substitute for any certified
hardware-and-software system, and is supplied as is, without warranty, under the GPL. The monitor
is an uncertified aid: it can be switched off, suspended by a loose strap, or delayed by the
platform's doze limits. → [What it is not](https://github.com/amorroma1/mfd-24#what-it-is-not)

### Why does the monitor stop when I take the watch off?

A watch on a table cannot answer, so every nudge to it is a false one. Vigilance suspends while
the watch is off the wrist and the dial says `OFF WRIST`.
→ [Off the wrist](https://github.com/amorroma1/mfd-24/blob/main/docs/DESIGN.md#off-the-wrist)

### How do I get the incident log off the watch?

`EXPORT LOG` in the vigilance section: a QR code for a phone camera, and the same packet as
audio tones (Bell 202 AFSK, 1200 Bd). The sound always carries the whole log; the QR carries
the newest entries that fit and says so. Starting the next watch empties the log, so export first.
→ [Exporting the incident log](https://github.com/amorroma1/mfd-24#export) · [Decoding the tones](https://github.com/amorroma1/mfd-24/tree/main/tools/afsk)

### What is the callsign on the export?

One of 1 980 names (`KILO-15`), derived from a salted hash of the watch's Android ID. The same
watch keeps it through reinstalls; the ID itself never leaves the watch.
→ [Exporting the incident log](https://github.com/amorroma1/mfd-24#export)

### What does it send over the network?

Weather (Open-Meteo, and METAR from the nearest aerodrome) every 30 minutes, and a daily release
check. No account, no analytics, no cloud. A hand-typed position replaces location entirely.
→ [Permissions](https://github.com/amorroma1/mfd-24#permissions)

### Why does it say `NO SITE`?

There is a position, and nothing in the on-watch index within 5 km. Most of the world is like
this. → [The 5 km site lock](https://github.com/amorroma1/mfd-24/blob/main/docs/DESIGN.md#the-5-km-site-lock)

### Can the dial be in my language?

The settings are in English, German, French, Italian, Japanese and Chinese, following the
watch's language. The dial stays English everywhere: `DUTY`, `Z`, `QFE` and the METAR line are
instrument nomenclature. → [Settings](https://github.com/amorroma1/mfd-24#settings)
