# QuickQR

<p align="center">
  <img src="public/QuickQR%20Speed%20Scan%20Icon.png" alt="QuickQR logo" width="120">
</p>

<p align="center"><b>Paste a link, get a QR code, download it.</b></p>

QuickQR is a QR code generator that runs entirely in your browser. It is a single HTML file with no build step and no backend. Your links and text are never sent to a server.

## Features

- **Instant QR codes** from any link or text (URLs, `mailto:`, `tel:`, Wi-Fi strings, plain text)
- **Download as PNG, SVG or PDF**
  - PNG: 560 × 560 image with a white margin
  - SVG: sharp vector output at any size
  - PDF: A4 page with the QR code centred and the link printed underneath
- **Copy image** straight to the clipboard
- **Automatic file names** based on the link, e.g. `docs.google.com/...` becomes `google-docs-...-qr.png`. You can edit the name before downloading.
- **Light, dark and automatic themes**, remembered between visits
- **Responsive layout**: two columns on desktop, stacked on mobile
- **Accessible**: keyboard support (press Enter to generate or download), screen-reader status messages, and reduced-motion support

## Getting started

No installation is needed.

1. Clone the repository:
   ```bash
   git clone https://github.com/ThisaraAriyawansha/quickqr.git
   cd quickqr
   ```
2. Open `index.html` in your browser.

An internet connection is needed the first time, because the QR and PDF libraries load from a CDN.

To publish it online, you can host the folder on any static host, such as GitHub Pages, Netlify or Vercel.

## How to use

1. Paste a link or type some text into **Link or text**.
2. Click **Generate** or press **Enter**.
3. Optionally change the **File name** and pick a **Format** (PNG, SVG or PDF).
4. Click **Download**, or **Copy image** to paste it somewhere else.
5. Click **Clear** to start again.

## Project structure

```
quickqr/
├── index.html   # The whole app: HTML, CSS and JavaScript
├── public/      # App icon (PNG and WebP)
└── README.md
```

## Built with

- Plain HTML, CSS and JavaScript
- [qrcodejs](https://github.com/davidshimjs/qrcodejs) for QR code generation
- [jsPDF](https://github.com/parallax/jsPDF) for PDF export

## Author

**Thisara Ariyawansha** – [GitHub](https://github.com/ThisaraAriyawansha)
