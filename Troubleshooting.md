# Troubleshooting

Before opening an issue, check the dial against this page — most of what looks odd is a decision,
and the reason is written down in the [design notes](https://github.com/amorroma1/mfd-24/blob/main/docs/DESIGN.md).

## The dial

| You see | It means |
|---|---|
| An empty weather row | No weather: location not granted, weather switched off, or the first fetch has not landed yet. |
| `NO SITE` | There is a position, and nothing in the index within 5 km. |
| No site row at all | No position at all — grant location, or type one in under **Position**. |
| `OFF-DUTY` | No watch set, one cancelled, or one already served (a served watch leaves the dial after an hour). |
| `OFF WRIST` | Vigilance is on and suspended because the watch reads as not worn. |
| Dashes in a sensor slot | No reading yet, or the permission for that slot has not been granted. |
| Settings back at their defaults after an update | The release changed the settings list; the platform invalidates the stored style. |

Full table: [Reading the dial when something is missing](https://github.com/amorroma1/mfd-24/blob/main/docs/DESIGN.md#reading-the-dial-when-something-is-missing).
Permissions and what each one costs if refused: [Permissions](https://github.com/amorroma1/mfd-24#permissions).

## Installing

- **The face is not in the picker after `adb install`.** On Wear OS 5 and newer this is the
  platform refusing AndroidX watch faces — see [Compatibility](https://github.com/amorroma1/mfd-24#compatibility).
- **`adb connect` fails.** The wireless-debugging port changes every time it is toggled, and the
  pairing port is not the connect port. → [Route 2 — a computer with ADB](https://github.com/amorroma1/mfd-24/blob/main/docs/INSTALL.md#route-2--a-computer-with-adb)
- **Is this the real build?** Compare the APK's SHA-256 with the one in the release notes.

## Reporting a bug

Open an [issue](https://github.com/amorroma1/mfd-24/issues/new?template=bug_report.md) with the watch model, the Wear OS version,
the MFD-24 version from `ABOUT`, and a logcat if you can take one. Questions go to
[Discussions](https://github.com/amorroma1/mfd-24/discussions).
