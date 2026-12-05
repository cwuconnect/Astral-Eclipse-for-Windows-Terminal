
# Astral Eclipse for Windows Terminal

![Windows Terminal](https://img.shields.io/badge/Windows%20Terminal-Color%20Scheme-23262E?logo=windows-terminal&logoColor=00E8C6)
![Theme](https://img.shields.io/badge/Theme-Dark-D17AF2)
![Format](https://img.shields.io/badge/Format-JSON-FFE66D)

**A cosmic-inspired dark color scheme for Windows Terminal.**

Astral Eclipse pairs a charcoal canvas with mint accents, lavender purple, rose pink, and warm golden highlights. Adapted from the Astral Eclipse Notepad++ theme, it brings the same visual identity to PowerShell, Command Prompt, WSL, Git Bash, and other shells running inside Windows Terminal.

## Features

- Exact background, foreground, cursor, and selection colors from the original Notepad++ theme.
- A complete 16-color ANSI palette with normal and bright variants.
- Soft lavender text, cool gray neutrals, and vivid syntax-inspired accents.
- Native Windows Terminal JSON configuration; no additional software or fonts required.
- Designed to complement the Astral Eclipse editor theme for a consistent development environment.

## Color palette

### Interface colors

| Role | Hex |
| --- | --- |
| Background | `#23262E` |
| Foreground | `#D5CED9` |
| Cursor | `#00E8C6` |
| Selection | `#384D5D` |

### ANSI colors

| Color | Normal | Bright |
| --- | --- | --- |
| Black | `#20232B` | `#969BA7` |
| Red | `#F1836D` | `#FF786C` |
| Green | `#96E072` | `#B2E994` |
| Yellow | `#F4B455` | `#FFE66D` |
| Blue | `#7CB7FF` | `#A6CFFF` |
| Purple | `#D17AF2` | `#F47DA9` |
| Cyan | `#65B7C9` | `#00E8C6` |
| White | `#D5CED9` | `#F1EDF5` |

The original editor theme defines syntax and interface colors rather than a distinct ANSI palette. This terminal adaptation maps those colors to ANSI roles. Bright blue (`#A6CFFF`) and bright white (`#F1EDF5`) are newly derived shades; all other values are present in the original XML theme.

## Installation

### 1. Add the color scheme

1. Open Windows Terminal and press **Ctrl + ,** to open Settings.
2. Select **Open JSON file**. Consider backing up your existing `settings.json` before editing it.
3. Open [`astral-eclipse.json`](astral-eclipse.json) and copy its entire JSON object.
4. Find the top-level `"schemes"` array in `settings.json` and paste the object into it. If the array already contains schemes, separate the objects with commas. If there is no `schemes` property, create one at the top level.
5. Save `settings.json`.

The downloaded JSON is a single color scheme object, not a complete Windows Terminal settings file. Do not replace your existing `settings.json` with it.

### 2. Activate Astral Eclipse

1. In Windows Terminal Settings, open **Profiles → Defaults → Appearance**.
2. Choose **Astral Eclipse** under **Color scheme**.
3. Save your changes.

To apply it to only one shell, select that profile instead of Defaults. Existing profile-specific color scheme settings may override the default.

Alternatively, add the following property to your existing `profiles.defaults` object or to an individual profile in `settings.json`:

```json
"colorScheme": "Astral Eclipse"
```

If you use a theme configuration that switches color schemes between light and dark modes, ensure Astral Eclipse is selected for the mode you want to use.

## Recommended appearance

These settings are optional. They are intended to preserve the original charcoal canvas and mint cursor, with a clean, spacious terminal layout.

| Setting | Suggested value |
| --- | --- |
| Font | CaskaydiaCove Nerd Font (if installed), or Cascadia Mono |
| Font size | 12 pt |
| Font weight | Normal |
| Cursor shape | Filled box |
| Opacity | 100% |
| Acrylic | Off |
| Padding | 12 px |
| Intense text style | Bright colors |
| Retro terminal effect | Off |

Example profile settings (merge these into your existing `profiles.defaults` object, keeping any unrelated settings):

```json
{
    "colorScheme": "Astral Eclipse",
    "cursorShape": "filledBox",
    "font": {
        "face": "Cascadia Mono",
        "size": 12,
        "weight": "normal"
    },
    "opacity": 100,
    "useAcrylic": false,
    "padding": "12",
    "intenseTextStyle": "bright",
    "experimental.retroTerminalEffect": false
}
```

Nerd Fonts are optional and can be useful with prompts that display special icons. A transparent background, acrylic effect, or background image may change the apparent colors.

## Compatibility and limitations

The scheme uses the standard Windows Terminal color scheme format and is intended for modern Windows Terminal profiles, including PowerShell, Command Prompt, WSL and Git Bash. Programs using ANSI palette indices will inherit the configured colors. Programs that emit explicit RGB colors or provide their own syntax highlighting (such as PSReadLine, Oh My Posh, Starship, or terminal editors) may require separate theme configuration.

The JSON has been checked for valid syntax and a complete 16-color palette; visual rendering has not been tested in a live Windows Terminal session.

For more information, see the [Windows Terminal color schemes documentation](https://learn.microsoft.com/en-us/windows/terminal/customize-settings/color-schemes).

## Project files

```text
.
├── README.md
└── astral-eclipse.json
```

## Credits

Astral Eclipse for Windows Terminal is adapted from the **Astral Eclipse Notepad++ theme (v1.0, Project Edition)**. Its original XML identifies the following upstream projects:

- [Andromeda](https://github.com/EliverLara/Andromeda) by Eliver Lara — original palette inspiration and its unofficial Notepad++ port.
- [Dracula](https://draculatheme.com/) — the original editor theme incorporates lexer structure adapted from Dracula Accessible.

This is an independent adaptation, not an official Windows Terminal, Andromeda, or Dracula release.

## Licensing and upstream notices

The original Astral Eclipse XML identifies its license as MIT and retains the upstream Andromeda copyright and permission notice below. The Dracula Accessible lexer metadata in that XML also identifies an MIT license. These acknowledgments are preserved for attribution; no new copyright holder is asserted here. Repository maintainers may add their own applicable license notice for this terminal adaptation.

### Original Andromeda MIT notice

Copyright (c) 2017 eliverlara@gmail.com

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
