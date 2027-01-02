# Validation

Automated tests use fake devices and responses. They do not prove that a build works with a real light, so hardware results are listed separately under the version that was tested.

## 0.6.0-beta.4

Checked with Node.js 24.22.1 on an Apple Silicon Mac: 337 automated tests, no known dependency advisories, and official validation and packaging of both installers.

The Mac installer was also tested with a real light, as listed below. Dials, touch, Screen Mirror, automatic launch and Windows hardware were not tested in this version. Its control code is the same as 0.6.0-beta.3.

## Hardware results

Mac setup through 0.6.0-beta.3: Apple Silicon, macOS 27.0.1, Stream Deck 7.6.0, Stream Deck +, Nanoleaf Desktop 3.0.1–3.0.2, NL82K2. For 0.6.0-beta.4: macOS 27.3.1, Stream Deck 8.0.1, Nanoleaf Desktop 3.0.3.

| Version | Date | Passed |
| --- | --- | --- |
| 0.6.0-beta.4, Mac | 2027-01-02 | Update with settings kept; power, scene and brightness keys |
| 0.6.0-beta.3, Mac | 2026-10-26 | Update with settings kept; power, scene and brightness keys; opening a closed Nanoleaf Desktop from a scene key |
| 0.6.0-beta.3, Mac | 2026-10-28 | Opening the app again after quitting it; five quick presses of a scene key; leaving the folder before a scene is sent |
| 0.6.0-beta.2, Windows | 2026-10-23 | Key section of the checklist. The exact setup and the result of each key were not recorded |
| 0.5.0-beta.1, Mac | 2026-10-18 | Screen Mirror start, stop, toggle, and start with the app closed |
| 0.4.0-beta.3, Mac | 2026-10-18 | Power, scenes, brightness, dials and touch; recovery after restart, sleep, USB reconnection and long idle |

## Known problems

- Stopping Screen Mirror can change the light's power state or make it flash.
- With 0.5.0-beta.2, Screen Mirror showed ON but the light did not follow the screen. Restarting Nanoleaf Desktop fixed it. The cause is unknown.
- Nanoleaf Desktop stopped responding once when it was quit while still starting. The cause is unknown.

## Not verified

- Windows: automatic launch, dials, touch, brightness at 0% and 100%, settings after an update, and recovery. See [Windows support](WINDOWS.md).
- Mac, 0.6.0 builds: dials and touch, Screen Mirror, recovery after sleep, restart and USB reconnection, brightness at 0% and 100%, and pressing a key within 15 seconds of the app's first launch after quitting it.
- macOS 13, Stream Deck 7.1, Intel Macs, Windows 10, Windows on ARM, and other Stream Deck models.
