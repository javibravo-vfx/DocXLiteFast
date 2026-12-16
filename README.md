<div align="center">
  <img src="assets/icon256.png" width="96" alt="DocX Lite Fast logo">
  <h1>DocX Lite Fast</h1>
  <p><strong>A fast, lightweight .docx editor that runs in the browser and saves files Word opens exactly as you left them.</strong></p>
</div>

## Download

No installation required: download [`index.html`](index.html) and open it in Chrome, Edge or Firefox.
It needs internet only the first time, to load two small libraries (JSZip and, for PDF export, jsPDF).

## Features

- **Word-faithful saving** — paragraphs you don't touch are written back byte for byte; edited paragraphs keep their original properties. Styles, numbering, headers, footers, images and embedded fonts are copied unchanged.
- **Looks like the original** — embedded fonts, character and paragraph styles, highlight, borders and shading, numbered and bulleted lists, styled tables, images, drop caps, page breaks and table of contents with dot leaders.
- **Real pages** — separate sheets with shadows, text flowing line by line from page to page, and a side-by-side view when two pages fit on screen.
- **Classic Word 2003 layout** — menu bar, standard and formatting toolbars, rulers and status bar, in the 3D Camera Pin dark theme. Resizable window and side panel.
- **Side panel** — styles, document presets, paragraph, page setup, header & footer and a compatibility summary, all collapsible.
- **Presets with their own styles** — court filings (CABA / Nación and Provincia de Buenos Aires), thesis, APA paper, formal letter, CV and a **screenplay** template with Scene, Action, Character, Parenthetical, Dialogue and Transition styles (Tab switches between them, Enter moves to the next one). Applying a preset replaces the previous preset's styles.
- **Header & footer** — with page numbers (`{pág}`, `{total}`) that Word updates automatically.
- **Export** — PDF (all pages or a single page) and JPG (current page or all pages as a ZIP).
- **Writing helpers** — automatic capitalization at the start of sentences, Word-style context menu (Shift + right-click for spelling suggestions), optional spell check (off by default), mirrored margins for double-sided printing, zoom and Print / Web / Draft views.

## Limits

- Tables, images, links and fields are shown faithfully but stay protected (not editable) so they are saved untouched.
- Footnotes and endnotes are kept in the file but not displayed at the bottom of the page.
- Old `.doc` files and "Strict Open XML" `.docx` files are not supported.
- PDF and JPG exports are images of the pages (text is not selectable in the PDF).

---

<p align="center">If this saved you from opening Word and you'd like to support the project, buy me a coffee! ☕</p>

<p align="center">
  <a href="https://ko-fi.com/R6R51FQ52H"><img src="assets/kofi-support.svg" width="212" alt="Support me on Ko-fi"></a>
</p>
