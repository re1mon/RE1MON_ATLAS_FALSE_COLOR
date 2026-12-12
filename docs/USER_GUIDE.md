# RE1MON ATLAS False Color

## What it is

RE1MON ATLAS False Color is a three-plugin Eagle toolkit for checking exposure and tonal distribution while reviewing images. The Popup provides the full analysis workspace; the two Inspectors provide compact, always-available sidebar views.

## Install

1. In Eagle, remove older RE1MON ATLAS False Color or Waveform registrations if they are installed.
2. Install the three `.eagleplugin` files from the project `release\` folder:
   - `RE1MON_ATLAS_FALSE_COLOR_POPUP_1.0.0.eagleplugin`
   - `RE1MON_ATLAS_FALSE_COLOR_INSPECTOR_1.0.0.eagleplugin`
   - `RE1MON_ATLAS_WAVEFORM_INSPECTOR_1.0.0.eagleplugin`
3. Restart Eagle if an Inspector does not appear immediately.
4. Select a supported image in Eagle and confirm both Inspector panels update.

The source folders under `plugins\` are for development. The `.eagleplugin` files in `release\` are the installable deliverables.

## The three plugins

### False Color Popup

Open it from Eagle’s `Right-click > Plugin` menu. It provides:

- Full-resolution selected-image display and analysis.
- Original/False Color comparison with draggable split.
- Swap Sides, False Color toggle, and Notan view.
- Exposure gradient from black through midtone to clipping.
- IRE, HSL, and tonal classification readout under the cursor.
- Luma, RGB, and RGB Parade waveform modes.

![False Color Popup](screenshots/01_false_color_popup.png)

### False Color Inspector

This is the compact right-side Inspector view. It shows the selected image as a false-color exposure map and includes the exposure gradient. It uses a 128px maximum analysis sample to keep image browsing responsive.

![False Color Inspector](screenshots/02_false_color_inspector.png)

### Waveform Inspector

This is the compact right-side waveform view. It uses the selected image and displays its tonal distribution without changing the Eagle library.

![Waveform Inspector](screenshots/03_waveform_inspector.png)

## Typical workflow

1. Select an image in Eagle.
2. Use the Inspectors for a quick exposure check while browsing.
3. Open the Popup when you need the comparison view, pixel readout, Notan, or waveform modes.
4. Drag across the image to inspect a point and compare Original against False Color.
5. Switch waveform modes when you need overall luminance, RGB channels, or RGB Parade.

## Support

- GitHub: [RE1MON_ATLAS_FALSE_COLOR](https://github.com/Re1mon/RE1MON_ATLAS_FALSE_COLOR)
- Instagram: [@re1mon](https://www.instagram.com/re1mon/)
- X: [@GerardoJustel](https://x.com/GerardoJustel)

MIT License. See [LICENSE](../LICENSE).
