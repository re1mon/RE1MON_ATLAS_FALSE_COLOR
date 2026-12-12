# RE1MON ATLAS False Color

Eagle window plugin for the **RE1MON ATLAS False Color Popup**.

## Current behavior

- Reads the first selected Eagle item through `eagle.item.getSelected()`.
- Loads the selected item without modifying the Eagle library.
- Provides false-color comparison, pixel sampling, waveform modes, and Notan analysis.
- Keeps original Eagle files and metadata untouched.

## Development status

This is a Windows Eagle 4.0.0 development build. Package and install-test it before public distribution.

## Local test

1. Open Eagle.
2. Select an image.
3. Load this plugin through Eagle Developer Options.
4. Confirm the selected image appears in the viewer.

The popup uses a tiny black placeholder until Eagle provides a selected image; it does not bundle sample or reference imagery.

## Support

- GitHub: [Re1mon](https://github.com/Re1mon)
- Instagram: [@re1mon](https://www.instagram.com/re1mon/)
- X: [@GerardoJustel](https://x.com/GerardoJustel)

This plugin is distributed under the MIT License.
