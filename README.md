# Monokai Clarity

The clear Monokai for [Zed](https://zed.dev): a high-contrast **light + dark** pair tuned for all-day readability, keeping the original Monokai hue map.

- **Monokai Clarity Light** (day): warm off-white background, the Monokai hues darkened to WCAG AA so they stay readable on a bright screen. String (gold) and parameter (burnt orange) are split far apart in lightness to survive color blindness.
- **Monokai Clarity Dark** (night): deep warm background with bright, saturated Monokai hues, most tokens at WCAG AAA.

Same color map across both: keyword = pink/red, function = green, string = gold, number/constant = purple, type = cyan/teal (italic), parameter = orange (italic).

## Contrast (verified, vs editor background)

Light (bg `#fafaf5`): text 14.2 | keyword 5.6 | function 5.9 | string 5.0 | constant 6.3 | type 5.1 | param 7.3 | comment 6.6 (all >= AA).
Dark (bg `#1d1e18`): text 15.6 | keyword 5.8 | function 10.8 | string 11.8 | constant 8.0 | type 10.2 | param 7.7 | comment 6.3 (most AAA).

## Install (dev / local test)

1. Open Zed.
2. Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) -> `zed: install dev extension`.
3. Select this folder.
4. `theme selector: toggle` -> pick **Monokai Clarity Light** or **Monokai Clarity Dark**.

## Preview

See `_preview/preview.png` (a static render of the palette; not produced by Zed).

## Publish

Submitted to the Zed registry via the `zed-industries/extensions` repo (git submodule + PR).

## License

MIT. Hue map based on the original Monokai by Wimer Hazenberg.
