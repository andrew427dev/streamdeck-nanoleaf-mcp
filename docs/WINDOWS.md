# Windows support

The Windows 11 x64 version is **experimental**. Windows 10 and Windows on ARM have not been tested.

## What is included

Power, scenes, brightness keys, the brightness dial and the scene browser use the same code as the Mac version. Screen Mirror is not available: the action is hidden, and imported Screen Mirror keys are blocked.

## Opening Nanoleaf Desktop

When automatic launch is turned on for a key or dial, the plugin reads the installed-program entries in the registry with a fixed, read-only PowerShell script and checks the product name of the program it finds. It then starts that program directly.

It does not ask for administrator rights, change the registry, search the disk or download anything. If no installation or more than one is found, or PowerShell is blocked, open Nanoleaf Desktop yourself and try again.

## What has been tested

- Automated tests and packaging run on Windows in GitHub Actions with fake devices.
- On 2026-10-23, the key section below was reported as passed with 0.6.0-beta.2. The exact setup and the result of each key were not recorded.
- Later versions have not been tested on Windows hardware.

## Hardware checklist

- [ ] Power, scene and brightness keys, recording the exact versions used
- [ ] Brightness at 0% and 100%, and while the light is off
- [ ] Automatic launch turned off and on, including a slow start and repeated presses
- [ ] Brightness dial and scene browser: turn, press and touch
- [ ] Text size, Korean titles and display scaling
- [ ] Changing the device or leaving the page while a command is waiting
- [ ] Recovery after sleep, restart and USB reconnection
- [ ] Settings kept after an update
- [ ] An imported Screen Mirror key stays blocked
