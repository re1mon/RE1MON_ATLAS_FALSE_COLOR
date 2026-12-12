# RE1MON ATLAS False Color

Standalone Eagle cinematography analysis project.

![RE1MON ATLAS False Color](docs/social/RE1MON_ATLAS_FALSE_COLOR_SOCIALS.gif)

## Components

- `plugins\re1mon_atlas_false_color_popup` — **RE1MON ATLAS False Color Popup**.
- `plugins\re1mon_atlas_false_color_inspector` — **RE1MON ATLAS False Color Inspector**.
- `plugins\re1mon_atlas_waveform_inspector` — **RE1MON ATLAS Waveform Inspector**.

## Documentation

- [User Guide](docs/USER_GUIDE.md)
- [Marketplace Description](docs/MARKETPLACE_DESCRIPTION.md)

The project reads selected Eagle images for analysis and does not modify the Eagle library.

Each Eagle package includes the shared `logo.png` icon used in Eagle's plugin list and the popup entry under `Right-click > Plugin`.

## Current development test

1. Open Eagle and select an image.
2. Import `plugins\re1mon_atlas_false_color_popup` through Eagle Developer Options for the main popup.
3. Import `plugins\re1mon_atlas_false_color_inspector` and `plugins\re1mon_atlas_waveform_inspector` as local Inspector projects.
4. Confirm the False Color and Waveform modules appear independently in the Inspector.

Public distribution should use clean `.eagleplugin` packages created from Eagle after interactive installation testing.

Generated `.eagleplugin` files belong in the local, Git-ignored `release\` folder and should be uploaded as GitHub Release assets rather than committed to the source repository.

## Support

- GitHub: [RE1MON_ATLAS_FALSE_COLOR](https://github.com/Re1mon/RE1MON_ATLAS_FALSE_COLOR)
- Instagram: [@re1mon](https://www.instagram.com/re1mon/)
- X: [@GerardoJustel](https://x.com/GerardoJustel)

## License

MIT License. See [LICENSE](LICENSE).
