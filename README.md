# My Keyboard Layout

| Keys (Caps +) | Result    |
|---------------|-----------|
| a / o / u     | ä / ö / ü |
| A / O / U     | Ä / Ö / Ü |
| s             | ß         |
| S             | ẞ         |
| e / E         | €         |
| m             | —         |
| n             | –         |

This is a keyboard layout for people that want to type German umlaut characters while using a US-ANSI keyboard layout.

## Motivation

Windows provides a "US - International" keyboard layout, but this was not satisfactory for me because:

1. It rebinds Right Alt to AltGr

   This means the Right Alt key cannot be used for accessing menus etc.

2. Dead Keys are plentiful and somewhat frequently used characters

   The key-codes for <kbd>'</kbd>, <kbd>"</kbd>, <kbd>`</kbd>, <kbd>^</kbd>, and <kbd>~</kbd> are used for different accents, but I only need one set of these and I would like to be able to type quotes easily.

By contrast, this layout leaves Right Alt as just Alt and gates all non-standard characters behind a single dead key. The compromise is that only one set of accented characters can be typed.

## Installation

That dead key is scancode `VK_OEM_102` (0x56), which usually does not exist as a physical key on US-ANSI keyboards. I used my keyboard's software to remap the Caps Lock key to this scancode. In the software for my keyboard that scancode is labeled "ISO Backslash".

Apparently there is also a way to configure this in the Windows Registry, ymmw.

### Building yourself

1. Install the [Microsoft Keyboard Layout Creator (MSKLC)](https://www.microsoft.com/en-us/download/details.aspx?id=102134)

   This requires the `.NET Framework 3.5` windows feature to be enabled.

2. Open `windows/usumlaut.klc` in MSKLC and select `Project > Build DLL and Setup Package`
3. Run the generated `setup.exe`

### Prebuilt Package

If you don't mind running an exe from some guy on the internet on your computer with Administrator priviledges, you can download the package attached to the [latest Release](https://github.com/424ever/usumlaut/releases/latest) and run `setup.exe`.

### Set as Default

The menu path to set this as your default Keyboard Layout in Windows Settings is `Time & Language > Typing > Advanced Keyboard settings` (god I hate this program). It may be necessary to restart Settings after installation before the layout shows up.

## License

[MIT](./LICENSE)
