BELLY Engineering | Power Bank Analyzer
========================================

Files:
- index.html: application (also usable as a standalone HTML file)
- manifest.json and sw.js: PWA installation/offline support when hosted over HTTPS

iPhone X installation:
1. Host all three files on an HTTPS site.
2. Open the site in Safari.
3. Tap Share > Add to Home Screen > Add.

v2 changes:
- Fixed CSV export (proper line breaks and UTF-8 BOM for Excel).
- Power warning now uses the configurable rated output (default 45 W) instead of a fixed 18 W.

Important hardware limitation:
This version records readings entered from the USB Power Meter display. iOS Safari on iPhone X does not provide generic USB meter access through WebUSB. Automatic live readings require a meter with a documented Bluetooth/GATT or supported vendor protocol and compatible hardware/software. The exact USB meter make/model is needed before implementing automatic acquisition.

The application does not claim to read iPhone Battery Health, cycle count, internal battery temperature, or USB meter values automatically. Data is stored locally in the browser using LocalStorage. Export CSV/JSON regularly for backup.
