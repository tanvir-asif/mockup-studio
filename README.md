# Mockup Studio

A single-page, client-side tool for placing app or website screenshots into realistic device frames — complete with native browser/status bars — and exporting the result as a high-resolution PNG.

No build step, no dependencies, no server. Open the HTML file in a browser and it works.

## Features

- **Six device frames**: Browser window, MacBook, iMac, iPad, iPhone, and Samsung (Android), each with an accurate status bar or address bar.
- **Drag-and-drop or upload** a screenshot directly onto the preview.
- **Custom backgrounds**: eight curated gradient presets (charcoal, ink, slate, forest, plum, warm, ivory, blush) or any custom hex color, in radial-glow or solid style.
- **Editable caption text**: title, subtitle, and the URL shown in the device's address bar, with auto-contrast or manual caption color.
- **2× PNG export** rendered via HTML canvas, matching what's shown in the live preview.

## Usage

1. Open `index.html` in any modern browser.
2. Upload or drag a screenshot into the preview area.
3. Pick a device frame, background, and caption text.
4. Click **Download PNG (2×)** to export.

## Tech Stack

HTML, CSS, JavaScript.

## Project Structure

Everything lives in one file:

```
index.html   # markup, styles, and script
```

## Browser Support

Works in any modern evergreen browser (Chrome, Safari, Firefox, Edge). Relies on standard Canvas 2D and FileReader APIs.

## License

No license specified.
