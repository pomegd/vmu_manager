# VMU Manager

English | [日本語](README.md)

> **Note:** This English README is machine-translated. The [Japanese version](README.md) is authoritative; please refer to it if anything is unclear.

A Windows tool for managing and editing flash images and save data of the Dreamcast Visual Memory Unit (VMU).

| Japanese | English |
|---|---|
| ![Main window](screenshot/screenshot_00.png) | ![Main window English](screenshot/screenshot_00_en.png) |

## Disclaimer
- We are not responsible for any data corruption caused by using this tool. Please back up the data on your VMU in advance and use this tool at your own risk.
- This project is not affiliated with, supported by, or endorsed by SEGA in any way.

## Overview
VMU Manager is a Windows desktop application for viewing, importing, and exporting information of Dreamcast Visual Memory Unit (VMU) flash memory and individual save files.

It was created with the goal of providing an alternative to **VMU Explorer**, the long-standing de facto tool for VMU management released 20 years ago. While paying respect to VMU Explorer and the work of earlier developers, this tool revisits "what I wish it had" items and aims for ease of use in a modern environment.

## Features

### Flash image management
- Load / save Raw (`.vmu` / `.vmd` / `.bin`) and DCM (`.dcm`) formats
- Open multiple VMUs and switch between them
- Create a new VMU
- Edit the root block (VMU color + IconShape)
  - Displaying IconShape (= default icons) requires a Dreamcast BIOS

### Individual file management
- Switchable Icon view / List view
- Import / export `.vms` & `.vmi` / `.dci`
- Drag & drop supported
- CRC repair
- Clear the copy protection flag

### Image output
- Single icon (PNG) / animation (GIF) / PNG sequence
- Eyecatch image export

### ICONDATA.VMS creation
- Generate from a color image (required) + a monochrome image (optional) with one click
- Toggle Real Mode ON/OFF

Turning on Real Mode changes how the icon appears on the Dreamcast menu screen:

| Normal mode | Real Mode |
|---|---|
| ![Normal mode](screenshot/dc_menu_normal.png) | ![Real Mode](screenshot/dc_menu_real.png) |

### Others
- Copy & paste and drag & drop to move data between VMUs
- Create EXTRA.BG
- Create Jet Set Radio / Jet Grind Radio custom graffiti
- Detailed metadata view, Hex view
- Image preview for various formats
  - ICONDATA.VMS
  - EXTRA.BG
  - Pictures saved by DreamPassport / DreamKey
  - Jet Set Radio / Jet Grind Radio custom graffiti
  - Photos taken with D2's camera mode


## Usage

1. Launch `vmu_manager.exe`
2. Drag & drop a flash image onto the window, or choose `File → Open (Ctrl+O)`
3. Select items in the list and use right-click, the top menu, or drag & drop to operate
4. Save with `File → Save (Ctrl+S)` / `Save As (Ctrl+Shift+S)`

### Main shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+O` | Open |
| `Ctrl+N` | Create a new VMU |
| `Ctrl+S` | Save |
| `Ctrl+Shift+S` | Save As |
| `Ctrl+W` | Close VMU |
| `Ctrl+Shift+W` | Close all |
| `Ctrl+C` / `Ctrl+V` | Copy / paste data |
| `Ctrl+E` | Export data |
| `Delete` | Delete selected data |
| `Ctrl+Shift+P` | Preferences |

### Settings folder

The settings file is saved at `%APPDATA%\VmuManager\settings.json`.
You can open it directly in Explorer from `Help → Open settings folder`.

## Adding a language

Add `<language-code>.json` under the `lang/` folder and it will appear in the Preferences dropdown.

1. Copy `lang/ja.json` or `lang/en.json` and rename it (e.g., `lang/fr.json`)
2. Change `"_display_name"` at the top of the file to the name you want shown in the dropdown (e.g., `"Français"`)
3. Translate each key's value
4. Restart the application

Missing keys fall back to Japanese (ja) automatically.

## Future To-Do????
May or may not be implemented, depending on mood.

- Plugin support for per-game structure display
- Save editor functionality

## Acknowledgements
This tool builds on prior research and technical documentation from the following people and projects:
- **Speud** — developer of the de facto VMU management tool "VMU Explorer" ([BlueSwirl - Internet Archive](https://web.archive.org/web/20230427105200/https://bswirl.kitsunet.org/))
- **Marcus Comstedt** — various documentation on VMU file formats ([Dreamcast Programming](https://mc.pp.se/dc/))
- **KallistiOS** — Dreamcast development library. Referenced for BIOS data structures ([GitHub - KallistiOS](https://github.com/KallistiOS/KallistiOS))

## Credits

- [@pomegd](https://x.com/pomegd)

## License

This software is released under the [MIT License](LICENSE).

For a list of third-party open-source libraries used by this software and their license information, see [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
