# Elder Futhark XKB Keyboard Layout

A custom Linux keyboard layout (XKB) that types real Unicode Elder Futhark runes — not a font substitution trick. Switch between this and your normal layout (e.g. English) instantly, system-wide.

## What this is
This maps all 26 Latin keys to the 24 runes of the Elder Futhark, using true Unicode Runic codepoints (U+16A0–U+16FF). Shift+key still types the normal Latin uppercase letter, so switching layouts never locks you out of normal typing.

`u`/`v` share Uruz, and `j`/`y` share Jera — both historically justified, since early runic Uruz covered u/v/w sounds, and Jera's phonetic value is closer to English "y" than "j".

Two of the runes have more than one Unicode codepoint for what is the same letter, differing only in the shape drawn. This layout uses **U+16CB ᛋ** for `s` and **U+16DD ᛝ** for `x`. If you prefer the other forms, **U+16CA ᛊ** and **U+16DC ᛜ**, change those two lines in `futhark` — nothing else depends on them.

## Requirements
- Linux with X11 or XWayland support (most desktop environments)
- A font that supports Unicode Runic characters, e.g. [BabelStone Runic Elder Futhark](https://www.babelstone.co.uk/Fonts/ElderFuthark.html) (free, SIL Open Font License)

## Installation

1. Back up your existing layout registry:
```bash
   sudo cp /usr/share/X11/xkb/rules/evdev.xml /usr/share/X11/xkb/rules/evdev.xml.backup
```

2. Copy the symbols file into place:
```bash
   sudo cp futhark /usr/share/X11/xkb/symbols/futhark
```

3. Open the layout registry:
```bash
   sudo nano /usr/share/X11/xkb/rules/evdev.xml
```
   Add this block just before `</layoutList>`:
```xml
   <layout>
     <configItem>
       <name>futhark</name>
       <shortDescription>Fu</shortDescription>
       <description>Elder Futhark</description>
       <languageList>
         <iso639Id>non</iso639Id>
       </languageList>
     </configItem>
     <variantList>
       <variant>
         <configItem>
           <name>basic</name>
           <description>Elder Futhark (basic)</description>
         </configItem>
       </variant>
     </variantList>
   </layout>
```

4. Add the layout via System Settings → Input Devices → Keyboard → Layouts. Add "Elder Futhark (basic)" alongside your existing layout(s) — **don't remove your existing layout**, or you'll be locked into runes-only typing.

5. Set a switch shortcut under "Configure switching" → "Switch to next layout" (e.g. `Meta+F`).

## Key mapping

| Key | Rune | Name |
|---|---|---|
| a | ᚨ | Ansuz |
| b | ᛒ | Berkano |
| c | ᚦ | Thurisaz |
| d | ᛞ | Dagaz |
| e | ᛖ | Ehwaz |
| f | ᚠ | Fehu |
| g | ᚷ | Gebo |
| h | ᚺ | Hagalaz |
| i | ᛁ | Isa |
| j / y | ᛃ | Jera |
| k | ᚲ | Kenaz |
| l | ᛚ | Laguz |
| m | ᛗ | Mannaz |
| n | ᚾ | Nauthiz |
| o | ᛟ | Othala |
| p | ᛈ | Perthro |
| q | ᛇ | Eihwaz |
| r | ᚱ | Raidho |
| s | ᛋ | Sowilo |
| t | ᛏ | Tiwaz |
| u / v | ᚢ | Uruz |
| w | ᚹ | Wunjo |
| x | ᛝ | Ingwaz |
| z | ᛉ | Algiz |

## License
MIT — free to use, modify, and share.
