# Nanoleaf MCP for Stream Deck

An unofficial plugin I built to control the Nanoleaf PC Screen Mirror Lightstrip directly from Stream Deck. I handled both planning and development on my own.

[한국어](docs/README.ko.md) · [Download](https://github.com/andrew427dev/streamdeck-nanoleaf-mcp/releases)

![Power, scene, brightness and screen mirror keys above the brightness and scene dial displays](docs/buttons.png)

*Rendered by the plugin's own display code, not a photo of a real device. Scene names are examples.*

## Supported light

Only the **USB-connected Nanoleaf PC Screen Mirror Lightstrip (NL82K2)** is supported. Wi-Fi/LAN models and other USB models are not.

Stream Deck → Nanoleaf Desktop (local MCP server at `127.0.0.1:15765`) → USB → lightstrip

No API key, device IP address or Wi-Fi pairing is needed, but Nanoleaf Desktop must be running.

## Features

| Action | What it does |
| --- | --- |
| Power | On, off or toggle, with the current state shown on the key |
| Scene | Plays a scene saved in Nanoleaf Desktop |
| Brightness Up / Down | Changes brightness by a step of 1–100 points (default 5) |
| Brightness Dial | Turn to adjust by 1–100 points per tick (default 2), press to toggle power, tap to switch between bar, ring and number |
| Scene Browser | Press or tap to open the scene list, turn to select, press or tap to play |
| Screen Mirror (Mac only) | Starts, stops or toggles mirroring for all lights selected in Nanoleaf Desktop |

- The dial actions need a Stream Deck +.
- Each key or dial can open Nanoleaf Desktop when it is closed. This is off by default and set separately for each one. Stopping Screen Mirror never opens it.
- Artwork resizes to fit the Stream Deck title, and the dial's brightness text has three sizes.
- A command that may already have reached the light is never resent automatically.

## Install

| Requirement | Minimum |
| --- | --- |
| Mac | macOS 13, Apple Silicon |
| Windows (experimental) | Windows 11 x64 |
| Stream Deck app | 7.1 |
| Nanoleaf Desktop | A version with the local MCP server, with the light already set up |

These are the minimums the plugin declares. See [Validation](docs/VALIDATION.md) for the setups actually tested.

1. Download the `.streamDeckPlugin` file for your system from [Releases](https://github.com/andrew427dev/streamdeck-nanoleaf-mcp/releases).
2. Double-click it and follow the Stream Deck prompt.
3. Drag an action from the **Nanoleaf MCP** category onto a key or dial, then choose a device and, for Scene, a saved scene.
4. To control the light while Nanoleaf Desktop is closed, turn on **Launch the app if closed, then control the light** for that key or dial.

For Screen Mirror, first set the display, target lights and screen-recording permission in Nanoleaf Desktop.

## Known limitations

- Stopping Screen Mirror can change the light's power state or make it flash.
- Screen Mirror can show ON while the light does not follow the screen. Restarting Nanoleaf Desktop fixed the one recorded case; the cause is unknown.
- Nanoleaf Desktop may turn the light off at 0% brightness, or on when brightness is raised.
- After a timeout, check the light before pressing again. The command may already have been applied.
- On Windows, automatic launch, dials and touch have not been tested on real hardware. See [Windows support](docs/WINDOWS.md).

## Development

Requires Node.js 24. Tests use fake devices and never control a real light.

```sh
npm ci
npm test
npm run validate
npm run pack
```

See [Contributing](CONTRIBUTING.md), [Validation](docs/VALIDATION.md), [Releasing](docs/RELEASING.md) and the [Changelog](CHANGELOG.md).

## License

The code and original icons are under the [MIT License](LICENSE). Dependencies keep their own licenses. See also [Privacy](PRIVACY.md) and [Security](SECURITY.md).

The Nanoleaf logo is a trademark of Nanoleaf and is **not** covered by the MIT License. It comes from the [Nanoleaf website](https://nanoleaf.me/cdn/shop/files/nanoleaf_core_logo.svg). This plugin is not affiliated with or endorsed by Nanoleaf or Elgato.
