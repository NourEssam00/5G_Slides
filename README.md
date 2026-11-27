# 5G Survey and Research Project

Interactive presentation for **CSE364 – Mobile and Wireless Networks**, built with [Slidev](https://sli.dev/).

## Prerequisites

- [Node.js](https://nodejs.org/) (v18 or later recommended)
- `npm` (included with Node.js)

## Setup & Running Locally

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the development server:
   ```bash
   npm run dev
   ```
   This opens the presentation in your browser (typically at `http://localhost:3030`).

## Building for Production

To build a static web bundle (output to `dist/`):
```bash
npm run build
```

## Exporting to PDF

Slidev uses `playwright-chromium` to render slides into a PDF.

1. Install `playwright-chromium` (only needed once):
   ```bash
   npm install -D playwright-chromium
   ```

2. Export the presentation to PDF:
   ```bash
   npm run export
   ```
   This generates `slides-export.pdf` in the project root.

### Useful Export Options

- **Include click animations (`v-click` steps) as separate pages:**
  ```bash
  npx slidev export --with-clicks
  ```
- **Specify a custom output filename:**
  ```bash
  npx slidev export --output 5G-Presentation.pdf
  ```
- **In-browser alternative:** You can also open the Slidev navigation menu (bottom-left hover bar) → **Export** while running `npm run dev`.
