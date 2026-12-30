# FotoLoco

Make a print-ready photobook in your browser. Drop in photos or whole folders and FotoLoco lays them out page by page, without cropping or stretching. You then export a 300 DPI PDF with bleed, ready for a print service.

**Live site:** https://ahmadhadi.github.io/fotoloco/

Everything runs in the browser. Photos are never uploaded anywhere.

## What it does

- Automatic layout: a book solver splits photos into pages and keeps folders together; a page solver arranges each page with even gaps and exact aspect ratios.
- Resize any photo by dragging a corner; the rest of the page refits and overflow moves to a new page.
- Rotate photos, crop them into shapes (square, circle, oval, arch, hexagon and more), and freely move, scale and straighten them inside the mask.
- Text boxes, a cover title and a subtitle, each with its own English and Arabic font, size, colour, bold, italic, underline, strikethrough, case, alignment, lists and spacing. Arabic is laid out right to left.
- Shapes: 15 original generative patterns (dots, halftone, rings, waves, flow lines, arc tiles, iso cubes and more) that can sit in the photo grid, behind a text box, behind a page's photos or across the whole cover. Each has its own shape colour, background colour and opacity for both. You can also upload your own SVG shapes, which are cleaned and recoloured and stay in your browser.
- A cover with or without a title.
- Page templates: collages, posters and headline pages built on a grid of photo and text slots that follows the book's margins and gaps. Titles size themselves to fit, {month}, {year}, {date}, {place} and {chapter} fill in from the photos, and on headline pages a story flows from column to column with subheadings, a drop cap and column rules. Each page can have its own colour and natural, black-and-white or tinted photos.
- Date and place stamps on photos, read from the camera data (EXIF), with film-camera, clean or label looks. Place names are looked up only when you ask.
- Upload your own fonts (TTF, OTF, WOFF, WOFF2). They are used only in your browser.
- A design-tool layout: icon rail with Photos, Text, Cover, Layout and Format panels; a floating toolbar for whatever you select; quick actions above the selection; edit text right on the page; undo and redo.
- Folder tree, right-click menu, Spreads / Page / Grid views, page thumbnails, zoom and fullscreen.
- PDF export at 300, 200 or 150 DPI with bleed, plus warnings for low-resolution photos.
- Templates: Walk photobook (square book, colour chapter pages, one photo per page, running headers, spreads) and Zine photobook (strict black and white with adjustable grain, full-bleed pages, small centred photos, spreads, poem lines over a brush stroke). Any page can switch style: auto grid, full bleed, centred, spread, chapter, poem or blank.
- Print at home: presets for the Epson EcoTank L18050 (A3+ down to 4×6 in), and print sheets at the real paper size, one page or a spread per sheet, borderless or with crop marks.

## Collage pages on A4

`collage/index.html` is a small separate tool, in Arabic and English. It puts two album pages (145 × 200 mm by default) side by side on a landscape A4 sheet, with 1 to 9 photos per page, a choice of layouts, adjustable borders and gaps, date stamps, cut lines and a test sheet. The album is kept in the browser and can be saved as a single `.album` file. Photos are never uploaded.

## Fonts

The site uses free fonts from Google Fonts. To use your own fonts, use **Upload your own font** in the app.

## Credits

The layout approach is inspired by [fotobuch](https://github.com/EddyXorb/fotobuch). PDFs are written with [jsPDF](https://github.com/parallax/jsPDF) (MIT), which is bundled in `index.html`.
