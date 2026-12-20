# FileCaddy: tools to add, ranked

*20 December 2026. Based on FileCaddy's public tool list (151 tools), US Google search volumes for about 200 file-tool phrases, and a Mac App Store rival count per candidate.*

## The short version

1. **The biggest gap is MP3.** FileCaddy converts audio to M4A, WAV, AIFF, FLAC and Apple Lossless, but not MP3. Phrases about converting to MP3 are searched more than everything else on this list combined.
2. **Several of your existing tools have no page for their most-searched phrase.** "WebP to PNG" gets 165,000 US searches a month and FileCaddy already does it, but only "HEIC to JPG" has its own page. Pages cost far less than tools.
3. **The Publisher converter I suggested ranks near the bottom.** About 1,400 searches a month, flat, and it needs a bundled file reader. I would not prioritise it.
4. **One group fits Apple's newer on-device video features:** upscaling and smoother slow motion. Searches are rising and Mac App Store rivals are few.

## How to read the numbers

- **Search volume** is Google's US monthly average for the generic phrase, from Google Ads data. It is the first real demand data in this project.
- **Most of that traffic goes to free web converters.** The Mac-specific versions are tiny by comparison: "m4a to mp3" gets 49,500 a month, "m4a to mp3 mac" gets 140. Use the figures to compare tools with each other, not to forecast sales.
- **Trend** compares the last three months with the same months a year earlier. Above 1.0 is growth.
- **Rivals** is how many relevant Mac App Store apps one search returned (the search returns about 45 at most). Every tool here has rivals. For a pack sold at one low price that matters less than it did for a standalone app.

## Part 1: pages for tools you already have

No new code, as far as the public tool list shows. Each needs checking against what the tool really accepts.

| Phrase | US searches a month | Existing tool that covers it |
|---|---|---|
| webp to png | 165,000 | Convert Images |
| webp to jpg | 90,500 | Convert Images |
| mov to mp4 | 60,500 | Convert Video |
| png to jpg | 60,500 | Convert Images |
| jpg to png | 49,500 | Convert Images |
| heic to png | 49,500 | Convert Images |
| heic to pdf | 40,500 | Images to PDF |
| crop video | 27,100 (trend 1.58) | Resize & Crop Video |
| mkv to mp4, webm to mp4, avi to mp4 | 22,200 + 22,200 + 9,900 | Convert Video, if it accepts these |
| png to ico | 22,200 | Icon & Favicon Maker |
| unlock pdf | 14,800 | Add / Remove Password |
| rotate pdf | 9,900 | Organize Pages |
| txt to pdf, tiff to pdf | 8,100 + 6,600 | Convert Documents, Images to PDF |
| flatten pdf | 8,100 | Fill & Flatten Forms |
| auto captions | 2,900 (trend 1.65) | Make Clips, Transcribe, Burn in Subtitles |
| rar extractor mac, unzip mac, 7z mac | 1,900 + 1,300 + 720 | Zip & Unzip |

The last row matters more than its size suggests: those are searches that already say "Mac".

## Part 2: new tools, ranked

| # | Tool | Search interest (US, monthly) | Trend | Mac App Store rivals | Build effort |
|---|---|---|---|---|---|
| 1 | Convert to MP3 | mp4 to mp3 201,000; video to mp3 110,000; m4a to mp3 49,500; wav to mp3 33,100; ogg to mp3 9,900; flac to mp3 6,600 | Flat to slightly down | 40, priced $3.99–19.99 | Small: bundle an MP3 encoder |
| 2 | AVIF and SVG in Convert Images | svg to png 40,500; avif to jpg 33,100; avif to png 27,100; svg to pdf 3,600 | Flat | 9 for AVIF, 27 for SVG | Small: macOS reads AVIF itself |
| 3 | Upscale video and smooth slow motion | video upscaler 9,900; video enhancer 6,600; slow motion video 2,900; frame interpolation 2,400 | Rising: 1.36, 1.30, 1.51 | 9 for slow motion; upscaler not counted | Medium |
| 4 | E-book and comic conversion | epub to kindle 4,400; epub converter 2,900; mobi to epub 2,400; epub to mobi 2,400; mobi to pdf 2,400; pdf to kindle 2,400; cbz to pdf 1,900; cbr to pdf 1,900; azw3 to epub 1,300 | Mixed | 19, some at $39.99 | Comics small; Kindle formats medium |
| 5 | Camera RAW and Photoshop files in Convert Images | cr2 to jpg 2,900; psd to png 2,900; dng to jpg 2,400; psd to jpg 1,900; arw to jpg 1,600; nef to jpg 1,300 | Flat | 21 for RAW, 8 for PSD | Small: macOS decodes these itself |
| 6 | Bates numbering and PDF watermark | bates numbering 3,600; add watermark to pdf 1,900; pdf watermark 1,300 | Bates rising: 1.54 | 10 for Bates (8 released since 2025); 17 for watermark | Small: extends Add Page Numbers |
| 7 | Colourise and restore old photos | colorize photo 12,100; restore old photos 4,400; colorize black and white photo 2,900 | Mixed | 7 and 18, priced $7.99–16.99 | Medium: needs a bundled model |
| 8 | Alt text generator, plus a basic PDF accessibility check | alt text generator 2,900; pdf accessibility checker 1,900 | Checker rising: 1.38 | Not counted | Medium |
| 9 | Stabilise video | video stabilizer 2,900; stabilize video 2,900 | Slightly down | 10, priced $3.99–9.99 | Medium |
| 10 | MIDI to MP3 | 2,400 | Flat | 42 | Small once MP3 exists |
| 11 | Bank statement to Excel | bank statement converter 1,300; bank statement to excel 320 | Mixed | Not counted | Small: a preset of PDF to Excel |
| 12 | DjVu and XPS to PDF | djvu to pdf 2,900; xps to pdf 880; oxps to pdf 260 | Falling: 0.66, 0.59 | 25 and 14, priced $0.99–8.99 | Medium: bundled readers |
| 13 | Publisher to PDF | pub to pdf 880; publisher to pdf 390; open pub file on mac 110 | Mixed | 6, priced $9.99–49.99 | Medium to large: bundled reader |
| 14 | GPX viewer and converter; export Apple Notes | gpx viewer 1,300; export apple notes 480 | Rising: 1.46 and 1.85 | 3 for Notes export | Small to medium |

Notes on the top five:

- **1. Convert to MP3.** The numbers above leave out "mp3 converter" itself (673,000 a month), because much of that is people ripping from video sites. Even without it, this group is several times larger than any other gap. It also unlocks related phrases you can't fully serve today, such as "mp3 cutter" (14,800). The open-source MP3 encoder most apps use has licence conditions to check before bundling.
- **2. AVIF and SVG.** AVIF is the format websites increasingly serve, and people want it turned back into JPG or PNG. FileCaddy's public pages don't mention AVIF at all.
- **3. Upscale video and smooth slow motion.** This is the one item tied to what Apple has been adding: on-device video upscaling and frame-rate conversion in its video framework. I am working from memory on which macOS version introduced them, so that needs confirming before planning. It is also the only group where every phrase is rising.
- **4. E-books and comics.** Comic archives to PDF is quick, since FileCaddy already opens ZIP and RAR. Kindle formats are harder. The standalone rivals charge up to $39.99, which makes the pack look cheap.
- **5. RAW and Photoshop files.** If Convert Images already accepts these, this moves to Part 1 as pages only. The public pages don't say.

## Looked at and left out

| Idea | Why |
|---|---|
| DWG to PDF (3,600 searches) | Needs licensed drawing libraries; 29 rivals |
| Meme generator (450,000), voice changer (110,000) | Large, but owned by free web tools and off-topic for a file toolbox |
| Jupyter notebook or LaTeX to PDF | Needs a full toolchain installed |
| Audio to MIDI (5,400) | Needs a transcription model; 30 rivals |
| Visio, Outlook PST, Access, Microsoft Project viewers | Under 300 searches each |
| German e-invoice files | 210 US searches; the German market was not measured |
| Mail merge with attachments | 50 searches for the Mac phrase |

## What I'd do, in order

1. Write the Part 1 pages for tools that already exist. Start with the image format pairs and the "Mac" archive phrases.
2. Add MP3 output.
3. Add AVIF, SVG, RAW and Photoshop input to Convert Images, with a page per pair.
4. Build the video upscaling and slow motion tools, after confirming the Apple features and trying them on real footage.
5. Add Bates numbering and PDF watermark as a quick pair for legal and office users.

## Limits

- **US Google only.** No other countries, no App Store search data, and no data on what FileCaddy's own pages rank for today.
- **Generic phrases overstate what a Mac app can capture.** Web converters hold most of those results.
- **I judged FileCaddy's coverage from its website**, not from the app. A tool may accept formats its page doesn't mention.
- **Five App Store counts failed** (the search service refused those requests), so some cells say "not counted". Counts are also capped and carry no ratings.
- **Build effort is my estimate**, not a measured one.
- **The keyword lookups used data credits on your Rampify account**: two calls of about 100 phrases each, a few credits per call by its stated pricing.

## Sources

- filecaddy.app tool list, page list and full-text file, read 20 December 2026
- Google Ads search volumes via Rampify keyword lookup (US, English), two batches, 20 December 2026
- Apple App Store search results for Mac apps, 20 December 2026
