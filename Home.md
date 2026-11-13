# MFD-24 wiki

The documentation lives in the repository and is versioned with the code; this wiki is the
signpost to it, and the place where answers to questions asked in
[Discussions](https://github.com/amorroma1/mfd-24/discussions) get collected.

## Start here

- **[README](https://github.com/amorroma1/mfd-24#readme)** — what the face is, what you get, the
  pictures, install in four lines, settings, what it is not. Also in
  [Deutsch](https://github.com/amorroma1/mfd-24/blob/main/docs/i18n/README.de.md),
  [Français](https://github.com/amorroma1/mfd-24/blob/main/docs/i18n/README.fr.md),
  [Italiano](https://github.com/amorroma1/mfd-24/blob/main/docs/i18n/README.it.md),
  [日本語](https://github.com/amorroma1/mfd-24/blob/main/docs/i18n/README.ja.md) and
  [中文](https://github.com/amorroma1/mfd-24/blob/main/docs/i18n/README.zh.md).
- **[Install](https://github.com/amorroma1/mfd-24/blob/main/docs/INSTALL.md)** — ADB over Wi-Fi,
  step by step, from a computer or from a phone. Six languages under `docs/i18n/`.
- **[Compatibility](https://github.com/amorroma1/mfd-24#compatibility)** — Wear OS 3 and 4;
  why Wear OS 5 and newer refuse watch faces of this kind.
- **[Releases](https://github.com/amorroma1/mfd-24/releases)** — one current release, with the
  APK's SHA-256 in the notes.

## Deeper

- **[Design notes](https://github.com/amorroma1/mfd-24/blob/main/docs/DESIGN.md)** — the layout,
  how the dial works, the full settings reference, the degraded states, the tests, the data
  sources. Read this before opening an issue about behaviour that looks odd: most of it is a
  decision, and the reason is written down.
- **[The incident log and its export](https://github.com/amorroma1/mfd-24#export)** — QR and
  AFSK tones, the packet format, the callsign.
- **[Decoding the tones](https://github.com/amorroma1/mfd-24/tree/main/tools/afsk)** — the
  Python receiver and the one-button Windows listener.
- **[Press kit](https://github.com/amorroma1/mfd-24/tree/main/docs/press)** — pictures and
  descriptions for anyone writing about the project.

## Questions

Ask in [Discussions](https://github.com/amorroma1/mfd-24/discussions). Bugs go to
[Issues](https://github.com/amorroma1/mfd-24/issues) with the watch model, the Wear OS version
and the MFD-24 version from `ABOUT`. Answers that turn out to be of general use are added to this
wiki as they come.

## In this wiki

- **[[FAQ]]** — short answers, each pointing at the document that gives the long one.
- **[[Troubleshooting]]** — what the dial means when something is missing, and what to check.
