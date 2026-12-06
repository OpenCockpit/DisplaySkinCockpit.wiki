# Development

This page is for those who want to change the skin or add a screen.

## The sources

The skin is written in the YAML format of [SkinMosaic](https://github.com/OpenCockpit/SkinMosaic/wiki). The files are in `src/skin/default/`:

| File | Content |
|---|---|
| `skin.yml` | The skin itself: it includes the shared definitions, the window style and all screens |
| `screen_<Name>Summary.ymlinc` | One screen of the display, for example `screen_InfoBarSummary.ymlinc` |
| `screenpart_*.ymlinc` | Parts that several screens use, for example the progress bar and the remaining time of the infobar |
| `windowstyle_1.ymlinc` | The window style of the display |

The shared definitions of the display skins are in the `Common` folder of the Cockpit sources and are copied into the skin when it is built:

| File | Content |
|---|---|
| `display_globals.ymlinc` | Includes the colours and the fonts |
| `display_fonts.ymlinc` | The fonts and the font sizes (see below) |
| `display_colors.ymlinc` | The colours (see below) |
| `screenpart_LCDBackground.ymlinc` | The background picture, `display_bg.png`, which every screen includes first |

## Building

`ymlcompile` turns `skin.yml` and the files it includes into one `skin.xml`. The build renames it to `skin_display.xml`, the name Enigma2 expects for a display skin, and installs it into `/usr/share/enigma2/display/DisplaySkinCockpit/` with the pictures. See the SkinMosaic wiki for the tools and for the language.

## Fonts and sizes

| Name | Font and size |
|---|---|
| `$F_small` | FdLcD, 30 |
| `$F_medium` | FdLcD, 45 |
| `$F_big` | FdLcD, 55 |
| `$F_bigger` | FdLcD, 60 |
| `$F_huge` | FdLcD, 80 |
| `$F_giant` | FdLcD, 120 |

`FdLcD` is the font of the display (`nmsbd.ttf`). A second font, `FdLcDLight` (OpenSans Regular), is defined but not used by the screens at the moment. A screen uses the names and not the numbers, so the sizes can be changed in one place.

## Colours

| Name | Colour | Used for |
|---|---|---|
| `FdLcdTitleForeground` | `#7fffff` (light cyan) | Titles |
| `FdLcdAmber` | `#fcc800` | The frame of progress bars |
| `FdLcdRed` | `#f50808` | Defined, not used by the screens at the moment |
| `FdLcdBlack` | `#000000` | Defined, not used by the screens at the moment |

## A screen

Every screen has the resolution of the display, includes the background first and then places its widgets, for example a label with the converter that gives the text:

```yaml
screen:
  name: "InfoBarSummary"
  position: "fill"
  resolution: "396,240"
  children:
    - xmlinc:
        file: "screenpart_LCDBackground.ymlinc"
    - xmlinc:
        file: "screenpart_LCDInfoBarProgramName.ymlinc"
    - xmlinc:
        file: "screenpart_LCDInfoBarProgress.ymlinc"
```

To add a screen:

1. Create `screen_<Name>Summary.ymlinc`. The name must be the name of the summary screen Enigma2 (or the plugin) opens on the display.
2. Include the background, then add the widgets. Take the sources of the screens that are there as examples: `source` names the data (for example `parent.title` for the title of the screen that is shown on the TV, or `session.Event_Now` for the current programme), and the `convert` shapes it (for example `ClockToText` or `EventTime`).
3. Add an `xmlinc` line for the new file to `skin.yml` and build.

The movie screens use the converters `COCMovieInfo` and `COCServicePosition` of ComponentsCockpit, which is why the skin depends on it.
