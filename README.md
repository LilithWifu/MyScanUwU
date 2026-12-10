# MyScanUwU
MyScanUwU

A free, simple scanning app for Windows, made for the Canon CanoScan LiDE 100.
Scan, tidy up, protect and save your documents as PDFs. Everything stays on your PC.

Download the latest version (Windows 10 / 11)

Quick start
Plug in your scanner and check it shows in Windows Settings > Printers & scanners.
Install and open MyScanUwU.
Pick a preset on the Presets menu (or just use the defaults) and press Scan.
Drag pages to reorder them, right-click a page to fix it.
File > Save as PDF.
<!-- Add screenshots here after uploading them to the assets folder, then remove the comment marks: ## Screenshots ![Main window](assets/screenshot-main.png) ![Tools menu](assets/screenshot-tools.png) ![Hide private details](assets/screenshot-hide.png) -->
Features

Scanning

Presets: Certificate, Transcript, ID card (front and back on one A4 page), Photo
Batch scan and double-sided scan (scan all fronts, then all backs, and the pages are put in order)
After-scan helpers: auto-crop, auto-straighten, clean up (white background), skip blank pages
A progress bar that tells you what is happening (Scanning, Saving PDF, Reading text...)

Pages

Page thumbnails: drag to reorder, right-click menu, multi-select, undo
Rotate, crop, brightness and contrast, remove blank pages
Autosave: your pages come back if the app closes by accident

PDF and documents

Save as PDF, merge, split or extract pages, compress for upload, PDF to pictures
Password protect (AES-256) and remove password
OCR searchable PDF and copy text from a page, as text or Word (needs Tesseract, see below)

Privacy tools

Hide private details with black boxes, with automatic IC number finding
Watermark (for example "For job application only")
Signature or text stamp (for example CERTIFIED TRUE COPY), page numbers and date
Passport photo sheet (35 x 50 mm and other sizes on 4x6, 5x7 or A4 paper)

Dark and light themes are included.

Install

Easiest: download MyScanUwU-Setup.exe from the Releases page and run it. Windows may say "unknown publisher". Click More info, then Run anyway.

From source (Windows 10/11, Python 3.12 or 3.13):

pip install -r requirements.txt
python MyScanUwU.py
Optional: reading text (OCR)

OCR searchable PDF, Copy text from page and Find and hide IC numbers need the free Tesseract OCR for Windows. Tick English and Malay when installing. Everything else works without it.

Troubleshooting
Problem	What to do
"No scanner found"	The scanner must appear in Settings > Printers & scanners. Canon lists no Windows 10 driver for the LiDE 100. Many people get it working with Canon's Windows 8.1 driver, and Windows Update sometimes installs one under optional updates. Then use Scanner > Refresh.
OCR or "Find IC numbers" does nothing	Install Tesseract (see above). If the app cannot find it, it asks you to pick tesseract.exe.
Windows shows "unknown publisher"	Click More info, then Run anyway. Signing the app costs money, so it is not signed yet.
The app closed before I saved	Open it again and click Yes on "Restore your pages?".
I forgot a PDF password	It cannot be recovered. That is how AES-256 protection works.
Tested on

Windows 10 with the Canon CanoScan LiDE 100. Other scanners that Windows lists under Printers & scanners may work, but they are untested.

Privacy

Everything runs on your own PC. Nothing is uploaded, and there is no account or tracking. Your settings are stored in your user folder, and your pages are autosaved there until you close the app on purpose.

Build the .exe yourself
Install Python and run build_exe.bat. The app is created in dist\MyScanUwU\.
Optional installer: open MyScanUwU.iss in Inno Setup and compile.
Roadmap
Save folder and file-name pattern, with auto-save after each scan
Scan counter
Bahasa Malaysia interface
Contributing

Found a bug or have an idea? Open an Issue. For a bug, please say what you clicked, what you expected, and add a screenshot. Pull requests are welcome.

Credits

Built with Pillow, pypdf, pypdfium2, cryptography, pywin32 and, for OCR, Tesseract.

<!-- Add the logo artist here if you know who made the UwU face: Logo: ... -->
Changelog
3.3 First public release.
Disclaimer

Not affiliated with Canon. "Canon" and "CanoScan" are trademarks of Canon Inc.
(Tbh all of it is ai but if it work it work lol)
