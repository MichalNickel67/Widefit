# Widefit

**Refits any wallpaper to your screen's exact resolution, without stretching it.** I made it because most wallpapers are
16:9 and my monitor isn't, so they end up cropped, stretched or with black bars.

![Windows](https://img.shields.io/badge/Windows-10%20and%2011-0078D4)
![Go](https://img.shields.io/badge/Go-app-00ADD8?logo=go&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-interface-F7DF1E?logo=javascript&logoColor=black)
![ONNX Runtime](https://img.shields.io/badge/ONNX%20Runtime-WebGPU-005CED?logo=onnx)

<img src="docs/images/widefit.webp" alt="Widefit's window, switching between the ways to fit a wallpaper to an ultrawide screen" width="100%">

[**Download the installer**](https://github.com/MichalNickel67/Widefit/raw/main/WidefitSetup.exe) (97 MB, Windows)

## Six ways to fit a picture

A 1920 × 1080 wallpaper on a 3440 × 1440 screen:

<table>
<tr valign="top">
<td width="50%"><img src="docs/images/fill.webp" alt="Fill"><br><b>Fill</b> paints new scenery into the empty sides, carrying on what's in the picture.</td>
<td width="50%"><img src="docs/images/crop.webp" alt="Crop"><br><b>Crop</b> covers the whole screen and trims the rest. Drag the picture to choose what stays.</td>
</tr>
<tr valign="top">
<td><img src="docs/images/blur.webp" alt="Blur"><br><b>Blur</b> fills the sides with a soft, darker copy of the picture.</td>
<td><img src="docs/images/mirror.webp" alt="Mirror"><br><b>Mirror</b> reflects the edges. It works well on landscapes and abstract art.</td>
</tr>
<tr valign="top">
<td><img src="docs/images/colour.webp" alt="Colour"><br><b>Colour</b> picks colours that match the picture's edges.</td>
<td><img src="docs/images/stretch.webp" alt="Stretch"><br><b>Stretch</b> draws the picture's outer edge across the sides. Best for skies, gradients and plain backgrounds.</td>
</tr>
</table>

## How to use it

1. Open Widefit. It reads your screen's resolution by itself, or you can type any size.
2. Add wallpapers: drop them in, paste one, browse, or paste a link to a picture online.
3. Pick a fit style, then adjust the zoom, blur, seam and sharpness while the preview updates.
4. Save as PNG or JPG, or press **Set as desktop wallpaper**. *Save all* does every picture in one go.

It tells you how much a picture is being enlarged and warns you when it's too small to look sharp.

## How it works

- **The app** is written in Go. It runs a small web server that only your PC can reach and shows the interface in its own window
  using Edge or Chrome, which keeps the program itself to 14 MB.
- **The interface** is HTML, CSS and JavaScript, and the preview is drawn on a canvas at the size you'll save.
- **Fill** uses [LaMa](https://github.com/advimman/lama), an image inpainting model, through ONNX Runtime. It first checks the
  graphics card's answer against a known result, and falls back to the processor if anything is off. A fill takes
  seconds on a graphics card, or a minute or more on the processor.
- **Nothing is uploaded.** Everything happens on your PC, and it works offline.

## Install

Run [`WidefitSetup.exe`](https://github.com/MichalNickel67/Widefit/raw/main/WidefitSetup.exe). It doesn't need admin
rights. The installer isn't signed, so Windows may say the publisher is unknown: choose **More info**, then **Run anyway**.

## Credits

LaMa by Samsung AI Center (Apache 2.0), ONNX Runtime by Microsoft (MIT), and the Chakra Petch and IBM Plex fonts (SIL Open Font
License). The full notices are installed with the app.
