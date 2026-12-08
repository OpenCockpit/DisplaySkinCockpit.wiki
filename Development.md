# Development

This page is for those who want to change the skin or add a screen.

## The sources

The skin is written in ZAML, the language of [SkinMosaic](https://github.com/OpenCockpit/SkinMosaic/wiki). The files are in `src/skin/default/`:

| File | Content |
|---|---|
| `skin.zml` | The skin itself: it includes the shared definitions, the window style and all screens |
| `screen_<Name>Summary.zmlinc` | One screen of the display, for example `screen_InfoBarSummary.zmlinc` |
| `screenpart_*.zmlinc` | Parts that several screens use, for example the progress bar and the remaining time of the infobar |
| `windowstyle_1.zmlinc` | The window style of the display |

The shared definitions of the display skins are in the `Common` folder of the Cockpit sources and are copied into the skin when it is built:

| File | Content |
|---|---|
| `display_globals.zmlinc` | Includes the colours and the fonts |
| `display_fonts.zmlinc` | The fonts and the font sizes (see below) |
| `display_colors.zmlinc` | The colours (see below) |
| `display_defaults.zmlinc` | The default attributes of the widgets of the display skins |
| `screenpart_LCDBackground.zmlinc` | The background picture, `display_bg.png`, which every screen includes first |

## Building

`zmlcompile` turns `skin.zml` and the files it includes into one `skin.xml`. The build renames it to `skin_display.xml`, the name Enigma2 expects for a display skin, and installs it into `/usr/share/enigma2/display/DisplaySkinCockpit/` with the pictures. See the SkinMosaic wiki for the tools and for the language.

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

Every screen is laid out for the display (396x240): it includes the background first, then a table with a row for each line of the display, and the parts of the screen in the rows. As an example, the infobar:

```yaml
# screen_InfoBarSummary.zmlinc
screen:
  name: "InfoBarSummary"
  children:
    - include:
        file: "screenpart_LCDBackground"
        position: "0,0"
        width: "$width"
        height: "$height"
    - table:
        width: "$width"
        height: "$height"
        columns: ["*"]
        rows: [130, 20, "*"]
        spacing: "0,10"
        body:
          - row:
              - cell:
                  children:
                    - include:
                        file: "screenpart_LCDInfoBarProgramName"
                        width: "e"
                        height: "e"
          - row:
              - cell:
                  children:
                    - include:
                        file: "screenpart_LCDInfoBarProgress"
                        width: "e"
                        height: "e"
          - row:
              - cell:
                  children:
                    - include:
                        file: "screenpart_LCDInfoBarRemainingTime"
                        width: "e"
                        height: "e"
```

The name of the programme, the progress bar and the remaining time are the parts of the three rows (130, 20 and the rest, 10 pixels apart). A part takes the size of its cell (`e`), so a row can be made higher without touching the part. See [Authoring in ZAML](https://github.com/OpenCockpit/SkinMosaic/wiki/Authoring-in-ZAML) for the tables.

To add a screen:

1. Create `screen_<Name>Summary.zmlinc`. The name must be the name of the summary screen Enigma2 (or the plugin) opens on the display.
2. Include the background, then lay out the parts in a table. Take the sources of the screens that are there as examples: `source` names the data (for example `parent.title` for the title of the screen that is shown on the TV, or `session.Event_Now` for the current programme), and the `convert` shapes it (for example `ClockToText` or `EventTime`).
3. Add an `include` of the new file to `skin.zml` and build.

The movie screens use the converters `COCMovieInfo` and `COCServicePosition` of ComponentsCockpit, which is why the skin depends on it.
