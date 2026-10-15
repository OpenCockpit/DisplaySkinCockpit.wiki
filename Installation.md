# Installation

## Requirements

- A receiver with a **396x240 pixel** LCD/VFD front panel display whose image supports display skins.
- The package `enigma2-plugin-skincomponents-componentscockpit`. It is installed together with the skin and supplies the converters the movie screens use (the file size, the duration and the position of a movie).

## Installing the skin

Install the package `enigma2-plugin-skins-displayskincockpit`. It puts the skin into

```
/usr/share/enigma2/display/DisplaySkinCockpit/
```

with the file `skin_display.xml` and its pictures. Enigma2 looks for display skins in that folder.

## Selecting the skin

1. Press **MENU** and open *Setup* > *User Interface* > *Front Panel Display* > *Skin*. The entry is only there on receivers that can change the skin of their display.
2. Select **DisplaySkinCockpit** in the list. The preview picture shown is the one of the skin.
3. Confirm. Enigma2 asks to restart the user interface; the skin is used after the restart.

The display skin is independent of the skin of the main screen, so it does not matter which one you use for the TV.

## Changing back

Select another skin in the same list, for example the one that came with the image, and restart the user interface.

## Removing the skin

Remove the package `enigma2-plugin-skins-displayskincockpit`. If it is the selected display skin, select another one first, so that the display is not left without a skin.
