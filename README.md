# Vintage Newspaper Clip Generator

A single-page web app that lets you create a retro 1960s-style black-and-white newspaper clipping — right in your browser, no backend required.

Edit the headline, caption, and article text inline, drop in a photo (it's automatically converted into an authentic halftone-dot print), adjust the clipping size, customize the paper color, and export the result as a high-resolution PNG. Your last-used size and favorite colors are remembered for next time.

## Images
<img width="1400" height="1646" alt="newspaper-clip (2)" src="https://github.com/user-attachments/assets/fcbd4b89-33a2-4c08-8d3f-7f502062179f" />
<img width="1148" height="965" alt="image" src="https://github.com/user-attachments/assets/dee074f4-2d5d-43bc-8cb0-d45b8a3558dc" />

## Features

- 🖋️ **Click-to-edit** headline, kicker, caption, and body text (contentEditable, no forms)
- 📸 **Halftone photo conversion** — uploaded images are re-rendered with a real dot-pattern effect to mimic 1960s newsprint reproduction, not just a grayscale filter
- 🎨 **Custom Paper Colors** — choose any background color via color picker or HEX code, and save up to 7 favorite colors for quick access
- 🔠 Classic drop-cap first letter on export, styled with the free/open **PT Serif** typeface
- 📐 Adjustable clipping width and photo height, saved automatically for your next clipping
- 💾 One-click **PNG export** at 2x resolution (via [html2canvas](https://github.com/niklasvh/html2canvas))
- ⚡ Pure HTML/CSS/JS — open `index.html` and go, no build step, no dependencies to install

## Usage

1. Open `index.html` in a browser (or serve it with any static file server).
2. Click any text field to edit it.
3. Click the photo box to upload an image.
4. Select a custom background color using the color picker or HEX input, and click `+` to save it to your favorites.
5. Use the width/height sliders to resize the clipping.
6. Click **"Download as PNG"** to save the clipping to your computer.

## Tech

- Vanilla JavaScript, no framework or build tooling
- Web Storage API (`localStorage`) for persisting custom dimensions and favorite color palettes
- [html2canvas](https://github.com/niklasvh/html2canvas) for DOM-to-PNG export
- Canvas 2D API for the halftone/grayscale photo processing
- Google Fonts ([PT Serif](https://fonts.google.com/specimen/PT+Serif), SIL Open Font License) for authentic, license-free print typography

## License

Feel free to use, modify, and share.