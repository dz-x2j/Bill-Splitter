# Bill-Splitter

A phone-friendly web app that splits a shared bill.

## What it does

- Scan a receipt photo. Claude reads the items, tax and total.
- Split the bill evenly, with tip options.
- Or tap the items each person had to see what they owe, with tax and tip shared fairly.
- Copy an itemized list for one person or for the whole group, ready to paste into a text.

## Files

- `index.html` is the whole app. It has no build step.
- `vendor/` holds the free photo reader (Tesseract.js 5.1.1 and its English data, Apache 2.0 license). The photo is read on the phone and is never uploaded.
- `icon.png`, `icon-180.png`, `icon.svg` and `manifest.webmanifest` give the app its home screen icon.
