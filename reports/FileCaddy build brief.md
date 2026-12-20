# FileCaddy build brief: new pages and new tools

*Written 20 December 2026 for the session already working on FileCaddy tools. This file is self-contained: it needs nothing from the conversation that produced it.*

## 0. Read this first

**What this is.** A prioritised work list for FileCaddy, the Mac file toolbox (filecaddy.app, 151 tools, $14.99 once). It has two kinds of work:

- **Pages**: a website page (and matching in-app card) for a search phrase that an existing tool already serves.
- **Tools**: new capabilities, each with its own page.

**What it is based on.**

- FileCaddy's public site as read on 20 December 2026: `sitemap.xml`, `llms.txt`, `llms-full.txt`, `/new/` and individual tool pages.
- US Google monthly search volumes for 200 file-tool phrases (Google Ads data, 12-month average). The full table is in section 8.
- A Mac App Store search per candidate, to count rivals and see price ranges.
- Apple's developer documentation for the video APIs in tool T3.

**What it is not based on.** The author of this brief had no access to the FileCaddy source code or the app itself. Everything said about what FileCaddy "has" comes from the website. **Where the code and this brief disagree, the code wins.**

**Rules for whoever executes this.**

1. Before writing any page, confirm in the code that the tool does what the page will claim. Each item below lists the exact thing to confirm under "Verify first".
2. Follow the repository's existing conventions for tools, cards, pages, tests and copy. Section 1 describes the public pattern so you can recognise it; do not invent a parallel structure.
3. Never claim a capability the shipped build lacks. If something depends on an unreleased update, either hold the page or say so on the page, as the site does today ("arrives in the next update").
4. Take prices, tool counts and system requirements from wherever the site already sources them. Do not hard-code "$14.99" or "151 tools" from this brief.
5. Match the site's spelling and voice: British spelling ("Normalise", "Colour", "Optimise"), plain sentences, no hype.
6. Search volumes are for comparing items with each other. They are not traffic forecasts (see section 7).
7. If an item says "check licence", do that before adding the dependency, and record the result where the project records third-party licences.

## 1. How FileCaddy's site is built (observed pattern)

Every tool page on the live site follows the same shape. New pages must match it.

| Part | Pattern on the live site | Example (HEIC to JPG) |
|---|---|---|
| URL | `/<search-phrase>-mac/`, lower case, hyphens | `/heic-to-jpg-mac/` |
| H1 / title | The task, ending "on Mac" | "Convert iPhone HEIC photos to JPG on Mac" |
| Lead paragraph | "To <task> on a Mac, <method>: FileCaddy <what it does>. It's for <who>. FileCaddy is the Mac app we make." | "To convert iPhone HEIC photos to JPG on a Mac, make JPG copies: FileCaddy turns a whole folder…" |
| Presets | Short list, `Name: what it gives` | "JPG: 90% quality, keeps date and details" |
| Three steps | Drop files → choose (or "is already set up") → find results next to the originals | |
| Feature points | 3–4 lines, `Heading: one sentence` | "Keeps the photo's date: …" |
| Built-in comparison | One line: what the macOS built-in tool does, then "FileCaddy: …" | "Finder and Photos: … FileCaddy: Whole folders including subfolders…" |
| Limits note | One honest line when something is missing | "MKV, WebM and AVI input needs the next update…" |
| FAQ | 4–6 `Q:`/`A:` pairs. Always includes "Is there a free version of <Tool>?" and "Are my files uploaded?" | |

Other things the site keeps in step with the tool list, all of which need updating when a page or tool is added:

- `sitemap.xml`
- `llms.txt` (one line per tool: name, URL, one-sentence description)
- `llms-full.txt` (full page text per tool)
- `/tools/` index and the five category hubs (`/video-tools-mac/`, `/audio-tools-mac/`, `/image-tools-mac/`, `/pdf-tools-mac/`, `/file-tools-mac/`)
- `/new/` ("What's new", grouped by release)
- The tool count shown across the site
- JSON-LD on each page (the home page carries `SoftwareApplication`)

**Cards.** The site describes a "card" as an entry that opens an existing tool with a preset already chosen (example on the live site: "a Word to PDF card, which opens Convert Documents set to PDF"; HEIC to JPG says "HEIC to JPG is already set up"). Every page in workstream A should be backed by such a card, so the page's promise ("is already set up") is true in the app.

## 2. What is already planned (do not duplicate)

The live site already promises these for "the next update". Confirm their status in the code before starting related work.

| Promise on the live site | Where it appears |
|---|---|
| MP3 export, by bundling an MP3 encoder | Convert Audio, Extract Audio, Trim |
| MKV, WebM and AVI input, by bundling a video decoder ("the ffmpeg engine") | Convert Video, Compress Video, Extract Subtitles, Add Subtitle Track |
| Save as `.doc` (Word 97–2004), and a "Word to PDF" card | Convert Documents |
| Draw or type a signature in the app | Sign PDF |

Workstream B below is the page work that should ship together with the first two.

## 3. Workstream A: pages for tools that already exist

No new engine work. For each row: verify, add the card (preset), write the page to the section 1 pattern, update the lists in section 1, add tests in the project's usual way.

Volumes are US monthly searches. "Trend" is the last three months against the same months a year earlier; blank means no data.

| ID | Slug | H1 | Primary phrase (volume) | Also target | Opens tool → preset | Verify first |
|---|---|---|---|---|---|---|
| A1 | `/webp-to-png-mac/` | Convert WebP to PNG on Mac | webp to png (165,000) | webp to jpg (90,500); png to webp (14,800); jpg to webp (6,600) | Convert Images → PNG | WebP **input** decodes on every supported macOS. The live page only warns about WebP export |
| A2 | `/webp-to-jpg-mac/` | Convert WebP to JPG on Mac | webp to jpg (90,500) | | Convert Images → JPG | Same as A1 |
| A3 | `/png-to-jpg-mac/` | Convert PNG to JPG on Mac | png to jpg (60,500) | jpg to png (49,500) | Convert Images → JPG | Transparent areas become white (the live page says they do) |
| A4 | `/jpg-to-png-mac/` | Convert JPG to PNG on Mac | jpg to png (49,500) | | Convert Images → PNG | – |
| A5 | `/heic-to-png-mac/` | Convert HEIC to PNG on Mac | heic to png (49,500; trend 0.94) | | Convert Images → PNG | Capture date kept, as HEIC to JPG promises |
| A6 | `/heic-to-pdf-mac/` | Convert HEIC photos to PDF on Mac | heic to pdf (40,500; trend 1.08) | | Images to PDF | HEIC accepted as input to Images to PDF |
| A7 | `/mov-to-mp4-mac/` | Convert MOV to MP4 on Mac | mov to mp4 (60,500; trend 1.00) | | Convert Video → Fast (no re-encode) | Decide whether this is a new page or whether `/convert-video-to-mp4-mac/` already targets the phrase well enough. Its lead sentence is already about MOV to MP4. Do not publish two pages competing for one phrase |
| A8 | `/crop-video-mac/` | Crop a video on Mac | crop video (27,100; trend 1.58) | add text to video is **not** covered, do not mention | Resize & Crop Video | Free-form crop exists, not only fixed ratios. The existing page slug is `/resize-crop-video-mac/`; same duplication question as A7 |
| A9 | `/png-to-ico-mac/` | Convert PNG to ICO on Mac | png to ico (22,200; trend 0.82) | | Icon & Favicon Maker → Windows .ico | – |
| A10 | `/unlock-pdf-mac/` | Unlock a PDF on Mac | unlock pdf (14,800) | | Add / Remove Password → remove | Copy must say it removes a password **you know**. It must not suggest cracking |
| A11 | `/rotate-pdf-mac/` | Rotate PDF pages on Mac | rotate pdf (9,900) | | Organize Pages → rotate | Rotate all pages in one step is possible |
| A12 | `/flatten-pdf-mac/` | Flatten a PDF on Mac | flatten pdf (8,100; trend 1.14) | | Fill & Flatten Forms | Existing slug is `/flatten-pdf-form-mac/`; check whether a second page is warranted or the existing title should change |
| A13 | `/tiff-to-pdf-mac/` | Convert TIFF to PDF on Mac | tiff to pdf (6,600) | tiff to jpg (5,400); pdf to tiff (1,600) | Images to PDF | Multi-page TIFF becomes multi-page PDF |
| A14 | `/txt-to-pdf-mac/` | Convert a text file to PDF on Mac | txt to pdf (8,100; trend 0.81) | rtf to pdf (2,900); odt to pdf (2,400) | Convert Documents → PDF | – |
| A15 | `/auto-captions-mac/` | Add automatic captions to a video on Mac | auto captions (2,900; trend 1.65) | subtitle generator (1,900); video to text (6,600) | Whichever existing flow transcribes then burns in or attaches | A single flow exists. If it takes two tools today, the page must say so or a combined card must be added |
| A16 | `/rar-extractor-mac/` | Open RAR files on Mac | rar extractor mac (1,900; trend 1.19) | 7z mac (720); unzip mac (1,300; trend 1.31) | Zip & Unzip → Unzip | These phrases already contain "mac", so they convert better than their size suggests |
| A17 | `/pdf-to-text-mac/` | Convert PDF to text on Mac | pdf to text (9,900; trend 0.60) | pdf to markdown (3,600) | Extract Text (OCR) or Convert to Markdown | Plain `.txt` output exists |
| A18 | `/pdf-to-csv-mac/` | Convert PDF tables to CSV on Mac | pdf to csv (2,400) | bank statement converter (1,300, $11.45 a click in ads); bank statement to excel (320) | PDF to Excel → CSV | See also tool T10 |
| A19 | `/audio-joiner-mac/` | Join audio files on Mac | audio joiner (5,400) | | Merge Audio | Existing slug `/merge-audio-files-mac/`; duplication question as A7 |
| A20 | `/exif-viewer-mac/` | View photo EXIF data on Mac | exif viewer (2,400; trend 0.62) | | Media Info or Remove Metadata | Only if a tool can **show** image metadata today. If not, skip |

**Duplication rule for A7, A8, A12, A19.** Where an existing page already covers the phrase under a different slug, prefer improving that page's title, H1 and first FAQ to carry the exact phrase. Add a second page only if the existing page's main subject is different.

**Order within workstream A:** A1–A6, then A16, then A9–A14, then the rest.

## 4. Workstream B: pages to ship with the next update

These depend on the MP3 encoder and the bundled video decoder that the site already promises. Do not publish them before the capability is in a released build.

| ID | Slug | H1 | Primary phrase (volume) | Also target | Opens tool → preset |
|---|---|---|---|---|---|
| B1 | `/mp4-to-mp3-mac/` | Convert MP4 to MP3 on Mac | mp4 to mp3 (201,000; trend 0.76) | video to mp3 (110,000) | Extract Audio → MP3 |
| B2 | `/m4a-to-mp3-mac/` | Convert M4A to MP3 on Mac | m4a to mp3 (49,500; trend 0.87) | m4a to mp3 mac (140) | Convert Audio → MP3 |
| B3 | `/wav-to-mp3-mac/` | Convert WAV to MP3 on Mac | wav to mp3 (33,100; trend 0.88) | | Convert Audio → MP3 |
| B4 | `/flac-to-mp3-mac/` | Convert FLAC to MP3 on Mac | flac to mp3 (6,600; trend 0.82) | | Convert Audio → MP3 |
| B5 | `/ogg-to-mp3-mac/` | Convert OGG to MP3 on Mac | ogg to mp3 (9,900) | opus to mp3 (1,600); wma to mp3 (1,600); aac to mp3 (1,300) | Convert Audio → MP3. Needs OGG, Opus and WMA **input**, which comes from the bundled decoder, not the MP3 encoder |
| B6 | `/mp3-cutter-mac/` | Cut an MP3 on Mac | mp3 cutter (14,800; trend 0.82) | | Trim Video & Audio, MP3 in and MP3 out. The site says trimmed MP3s are saved as M4A today |
| B7 | `/mkv-to-mp4-mac/` | Convert MKV to MP4 on Mac | mkv to mp4 (22,200; trend 0.72) | | Convert Video |
| B8 | `/webm-to-mp4-mac/` | Convert WebM to MP4 on Mac | webm to mp4 (22,200; trend 0.82) | webm to gif (2,900) | Convert Video |
| B9 | `/avi-to-mp4-mac/` | Convert AVI to MP4 on Mac | avi to mp4 (9,900; trend 0.88) | wmv to mp4 (3,600); flv to mp4 (720) | Convert Video. WMV and FLV only if the decoder build includes them |

When these ship, also:

- Remove every "next update" note listed in section 2 from the live copy (Convert Audio, Convert Video, Compress Video, Extract Audio, Trim, Extract Subtitles, Add Subtitle Track).
- Rewrite the FAQ answers that currently say "Not yet" (for example "Can I convert WAV to MP3?").
- Add MP3 presets with stated bitrates, in the style of the existing M4A presets ("MP3 320 kbps: …", "MP3 192 kbps: …", "MP3 128 kbps: small files, voice").
- Carry tags and cover art across when converting to MP3, since Edit Audio Tags already handles MP3 tags.

**Deliberately excluded:** a page for "mp3 converter" (673,000) or anything about saving audio from video sites. Much of that traffic is about ripping from streaming sites. Download Video's existing copy already limits itself to videos the user may keep; do not widen it.

## 5. Workstream C: new tools

Ranked. Each has: what it does, why, how, acceptance checks, and its page. "Rivals" is the number of relevant Mac App Store apps one search returned (the search returns about 45 at most) and their paid price range.

### T1. AVIF and SVG in Convert Images

- **What:** accept AVIF and SVG as input to Convert Images; offer AVIF as an output if the system can encode it.
- **Why:** svg to png 40,500; avif to jpg 33,100 (trend 0.94); avif to png 27,100; svg to pdf 3,600; pdf to svg 5,400 (output side, optional). The live site does not mention AVIF anywhere. Rivals: 9 for AVIF ($4.99), 27 for SVG ($0.99–19.99).
- **How:** macOS's image framework decodes AVIF on the versions FileCaddy supports; confirm on macOS 14. For SVG, rasterise at a chosen pixel size or scale, keeping transparency. Prefer a system renderer; if one is not adequate, check licence before adding a library.
- **Accept when:** a folder of mixed AVIF files converts to JPG and PNG with dates kept; an SVG with transparency converts to PNG at 1×, 2× and a custom width with clean edges; unsupported cases produce a clear message, as the WebP export note does today.
- **Pages:** `/avif-to-jpg-mac/` ("Convert AVIF to JPG on Mac"), `/avif-to-png-mac/`, `/svg-to-png-mac/` ("Convert SVG to PNG on Mac"). Add `/svg-to-pdf-mac/` only if vector output is kept as vector.

### T2. Camera RAW and Photoshop files in Convert Images

- **What:** accept camera RAW (CR2, CR3, NEF, ARW, DNG, RAF, ORF, RW2) and PSD as input.
- **Why:** cr2 to jpg 2,900; psd to png 2,900; dng to jpg 2,400; psd to jpg 1,900; arw to jpg 1,600; nef to jpg 1,300; raw to jpg 1,000. About 14,000 together. Rivals: 21 for RAW (up to $39.99), 8 for PSD.
- **How:** macOS decodes these through its own image framework. **Verify first** whether Convert Images already accepts them; if it does, this is page work only and moves to workstream A.
- **Accept when:** RAW files from at least Canon, Nikon, Sony and an iPhone DNG convert with correct orientation and colour, and capture date is kept; a layered PSD converts as the flattened image.
- **Pages:** `/raw-to-jpg-mac/` ("Convert RAW photos to JPG on Mac", also answering CR2, NEF, ARW and DNG in the FAQ), `/psd-to-png-mac/` ("Convert PSD to PNG or JPG on Mac"). Add per-format pages (`/cr2-to-jpg-mac/` and so on) only if the project already uses that pattern elsewhere.

### T3. Upscale Video and Smooth Slow Motion

- **What:** two tools. Upscale Video raises resolution (for example 720p to 1440p or 1080p to 4K). Smooth Slow Motion raises frame rate, or slows a clip by generating in-between frames.
- **Why:** video upscaler 9,900 (trend 1.36); video enhancer 6,600 (1.00); slow motion video 2,900 (1.30); frame interpolation 2,400 (1.51). Every phrase is flat or rising, which is unusual in this data. Rivals: 9 relevant for slow motion ($0.99–3.99); the upscaler count failed and is unknown.
- **How:** Apple's Video Toolbox frame processor (`VTFrameProcessor`). Confirmed from Apple's documentation on 20 December 2026:

  | API | Minimum macOS |
  |---|---|
  | `VTFrameProcessor` | 15.4 |
  | `VTFrameRateConversionConfiguration` (frame interpolation) | 15.4 |
  | `VTMotionBlurConfiguration` | 15.4 |
  | `VTSuperResolutionScalerConfiguration` (upscaling) | 26.0 |
  | `VTTemporalNoiseFilterConfiguration` (denoise) | 26.0 |
  | `VTLowLatencySuperResolutionScalerConfiguration` | 26.0 |
  | `VTLowLatencyFrameInterpolationConfiguration` | 26.0 |

  FileCaddy supports macOS 14 and Intel. So these tools must be gated: show them only where the API is available, and otherwise show the kind of honest note the site already uses. Check each configuration's own "supported" query at run time; some effects need Apple silicon and some download a model on first use.
- **Accept when:** on a supported Mac, a 10-second 720p clip upscales to twice its size with audio kept and in sync; a 30 fps clip becomes 60 fps, and a 2× slow-motion version plays smoothly; on an unsupported Mac the tool explains why it is unavailable; long clips show progress and can be cancelled.
- **Pages:** `/upscale-video-mac/` ("Upscale a video on Mac"), `/slow-motion-video-mac/` ("Make smooth slow motion on Mac"). State the macOS requirement in the limits note.
- **Do not claim** results on faces, text or heavy compression until tested on real footage.

### T4. Comics and e-book conversion

- **What, phase 1:** CBZ and CBR to PDF, and PDF to CBZ. **Phase 2:** EPUB ↔ MOBI / AZW3, and "send-ready" EPUB for Kindle.
- **Why:** epub to kindle 4,400 (trend 1.15); epub converter 2,900 (1.17); mobi to epub 2,400 (0.53); epub to mobi 2,400 (0.66); mobi to pdf 2,400 (0.61); pdf to kindle 2,400 (1.26); cbz to pdf 1,900; cbr to pdf 1,900; azw3 to epub 1,300; pdf to cbz 320. Rivals: 19, with single-purpose apps at $39.99. Note the trend split: Kindle-bound phrases are rising, MOBI phrases are falling, because Kindle now accepts EPUB.
- **How, phase 1:** a comic archive is a ZIP or RAR of page images. FileCaddy already opens both, and already builds PDFs from images. Sort pages naturally (page2 before page10).
- **How, phase 2:** MOBI and AZW3 parsing needs a library; check licence (the best-known converter is GPL, which may not suit bundling). Only DRM-free files; say so, as EPUB to PDF does today. Given the falling MOBI trend, phase 2 can be limited to **reading** MOBI/AZW3 into EPUB or PDF, without writing MOBI.
- **Accept when:** a 200-page CBZ and a RAR5 CBR each produce one PDF in the right order at original image quality; a DRM-protected file is refused with a clear reason.
- **Pages:** `/cbz-to-pdf-mac/` ("Convert CBZ and CBR comics to PDF on Mac"); phase 2: `/mobi-to-epub-mac/`, `/epub-to-kindle-mac/` ("Get an EPUB onto a Kindle from a Mac", only if the tool really prepares a file Kindle accepts).

### T5. Bates Numbering and PDF Watermark

- **What:** two PDF tools. Bates Numbering stamps a prefix plus a zero-padded running number across many PDFs in sequence. PDF Watermark puts text or a logo on every page.
- **Why:** bates numbering 3,600 (trend 1.54, the strongest rise among PDF phrases); add watermark to pdf 1,900; pdf watermark 1,300; remove watermark from pdf 2,400 (**do not build or target this**). Rivals: 10 for Bates, 8 of them released since 2025; 17 for watermark ($7.99–9.99).
- **How:** both extend Add Page Numbers, which already places text on each page at a chosen position with a starting number. Bates adds: prefix and suffix, digit count, numbering that **continues across files** in the drop order, and a CSV index of file → first and last number. Watermark adds: text or image, opacity, angle, centre or tiled, behind or over content. **Verify first** that no PDF watermark exists already (the site lists Watermark for images and Watermark Video only).
- **Accept when:** three PDFs dropped together are numbered ABC000001 onward without gaps, the index CSV matches, and existing page content is not rasterised; a diagonal 30% "DRAFT" watermark appears on every page and text stays selectable.
- **Pages:** `/bates-numbering-mac/` ("Add Bates numbers to PDFs on Mac"), `/watermark-pdf-mac/` ("Add a watermark to a PDF on Mac").

### T6. Colourise and Restore Old Photos

- **What:** add colour to black-and-white photos; optionally reduce scratches and fading.
- **Why:** colorize photo 12,100 (trend 1.22); restore old photos 4,400 (0.83); colorize black and white photo 2,900 (0.66). Rivals: 7 and 18 ($7.99–16.99).
- **How:** needs a bundled on-device model. Check each model's licence and its size against the app's download size. Keep the site's "nothing is uploaded" promise; do not use a cloud service.
- **Accept when:** results on a test set of at least 20 varied photos are judged acceptable by a person, not only by a metric; originals are untouched; batch works.
- **Pages:** `/colorize-photo-mac/` ("Colourise black-and-white photos on Mac"; keep the American spelling in the slug because that is what people search).
- **Lower confidence than T1–T5:** quality is subjective and the model adds weight.

### T7. Alt Text Generator, with a basic PDF accessibility check

- **What:** write a one-sentence description for each image in a folder, saved to a CSV and optionally into the image's metadata. Separately, a simple check of a PDF for the common accessibility failures.
- **Why:** alt text generator 2,900 ($6.85 a click in ads); pdf accessibility checker 1,900 (trend 1.38, $7.45 a click). Small volume, high commercial value per search.
- **How, alt text:** an on-device image-description model. Apple's on-device language model accepts images on recent macOS on Apple-Intelligence-capable Macs; confirm the exact version and availability check in Apple's documentation before relying on it, and gate the tool as in T3.
- **How, PDF check:** report only what can be read directly: is the PDF tagged, does it have a title and language, do images have alternative text, is there a text layer. Offer fixes for title and language, and point to Make PDF Searchable for the text layer. **Do not call it a compliance check.** Free tools that check the full standard already exist (PDFix Desktop Lite, Lekt), and the page must not imply parity with them.
- **Pages:** `/alt-text-generator-mac/`, `/check-pdf-accessibility-mac/`.

### T8. Stabilise Video

- **What:** reduce camera shake.
- **Why:** video stabilizer 2,900 (0.81); stabilize video 2,900 (0.81). Rivals: 10 ($3.99–9.99), including a strong free one (Gyroflow).
- **How:** if the bundled video engine from section 2 includes stabilisation filters, use them (two-pass: analyse, then transform). Otherwise defer.
- **Page:** `/stabilize-video-mac/`.

### T9. MIDI to Audio

- **What:** render a MIDI file to MP3, M4A or WAV with a built-in instrument set.
- **Why:** midi to mp3 2,400. Rivals: 42. Low priority; only worth it because macOS can play MIDI with its own instruments and MP3 output will exist.
- **Page:** `/midi-to-mp3-mac/`.

### T10. Bank Statement to Excel (preset)

- **What:** a preset of PDF to Excel tuned for statements: date, description, amount and balance columns, multi-page tables joined, repeated headers dropped.
- **Why:** bank statement converter 1,300 ($11.45 a click, the highest in the data); bank statement to excel 320.
- **Accept when:** statements from at least five different banks produce one clean table each. If it cannot reach that, ship A18 only.
- **Page:** `/bank-statement-to-excel-mac/`. State that files stay on the Mac; that is the selling point against upload services.

### T11. DjVu and XPS to PDF

- **Why:** djvu to pdf 2,900 (trend 0.66); xps to pdf 880 (0.59); oxps to pdf 260 (0.50). Falling, with 25 and 14 rivals at $0.99–8.99.
- **How:** both need a reader library; check licence. Build only if the reader comes almost free with something already bundled.

### T12. Publisher to PDF

- **Why:** pub to pdf 880 (trend 0.84); publisher to pdf 390 (1.39); open pub file on mac 110. About 1,400 together. Rivals: 6 on the Mac App Store ($9.99–49.99), plus free routes.
- **How:** macOS cannot read `.pub`. The open-source reader used by LibreOffice would have to be bundled; check licence and output quality on real files first.
- **Priority:** low. Listed because it was proposed earlier; the search data does not support doing it soon.

### T13. Optional small ones

- **GPX viewer and converter:** gpx viewer 1,300 (trend 1.46); gpx to kml 320.
- **Export Apple Notes:** 480 (trend 1.85); only 3 rivals found.

## 6. Do not build

| Idea | Reason |
|---|---|
| Remove watermark from PDF or video | Usually someone else's mark; off-brand and a legal risk |
| DWG to PDF or DWG viewer | Needs licensed drawing libraries; 29 rivals |
| Meme generator (450,000), voice changer (110,000), photo collage maker (22,200) | Owned by free web and mobile tools; not file utilities |
| Jupyter notebook or LaTeX to PDF | Needs a full toolchain on the user's Mac |
| Audio to MIDI (5,400) | Needs a transcription model; 30 rivals |
| Visio, Outlook PST, Access, Microsoft Project viewers | Under 300 searches each |
| Mail merge with attachments | 50 searches for the Mac phrase |
| German e-invoice files | 210 US searches; the German market was not measured |
| Full PDF accessibility compliance tool | Free and paid Mac tools exist; the Windows standard tool's maker has said a Mac version is in development |

## 7. Order of work and definition of done

**Order.**

1. Workstream A, pages A1–A6 and A16.
2. Confirm status of the planned MP3 encoder and video decoder. When they are in a release build, ship workstream B on the same day and remove the "next update" notes.
3. T1 and T2 (image inputs) with their pages.
4. The rest of workstream A.
5. T5 (Bates and watermark).
6. T3 (video upscaling and slow motion), after trying the APIs on real footage.
7. T4 phase 1 (comics), then decide on phase 2.
8. T6–T10 as capacity allows. T11–T13 only if cheap.

**A page is done when:**

- [ ] The capability was confirmed in code, and a card opens the tool with the preset the page names.
- [ ] URL, H1, lead, presets, three steps, feature points, built-in comparison, limits note and FAQ follow section 1.
- [ ] The exact primary phrase appears in the title, the H1 and the first FAQ question.
- [ ] The FAQ includes the "free version" and "uploaded" questions in the site's standard wording.
- [ ] No other page on the site targets the same primary phrase.
- [ ] `sitemap.xml`, `llms.txt`, `llms-full.txt`, `/tools/`, the right category hub and structured data are updated.
- [ ] Nothing on the page describes a capability that is not in the released build.

**A tool is done when:**

- [ ] Its "Accept when" checks pass on real files, including a failure case with a clear message.
- [ ] It works on a whole folder, leaves originals untouched and writes results next to them, as every existing tool does.
- [ ] It is hidden or explained on Macs that cannot run it (macOS version, Intel, model not available).
- [ ] Any new dependency has a recorded licence check, and the app's privacy page still lists every network call truthfully.
- [ ] Its page meets the page checklist, `/new/` lists it, and the site's tool count is updated.

## 7a. How far to trust the numbers

- **US only, Google only.** No other countries and no App Store search data.
- **Generic phrases go mostly to free web converters.** Example: "m4a to mp3" has 49,500 searches a month; "m4a to mp3 mac" has 140. Rank items against each other with these figures; do not multiply them into a traffic forecast.
- **Google rounds volumes into bands** (880, 1,000, 1,300, 1,600 …) and merges close variants.
- **Trend** uses three months against the same three a year earlier, so it is noisy for small phrases. Blank means the data lacked one of the periods.
- **Rival counts are capped at about 45 per search and carry no ratings.** Five searches failed and are reported as unknown: video upscaler, comic conversion, alt text, bank statement, GPX.
- **Build effort and "how" notes were written without seeing the code.** Treat them as starting points.

## 8. Search data (all 200 phrases)

US monthly searches (Google Ads, 12-month average), cost per click in US dollars, and trend (last three months ÷ same three months a year earlier). Sorted by volume. The same data is in `File tool search volumes.csv`.

| Phrase | Searches | CPC | Trend |
|---|---|---|---|
| mp3 converter | 673,000 | 3.8 | 3.38 |
| meme generator | 450,000 | 3.51 | 1.29 |
| heic to jpg | 246,000 | 2.34 | 0.94 |
| pdf to word | 201,000 | 2.08 |  |
| mp4 to mp3 | 201,000 | 5.05 | 0.76 |
| webp to png | 165,000 | 1.82 |  |
| merge pdf | 165,000 | 1.31 |  |
| compress pdf | 135,000 | 1.25 |  |
| mp4 to gif | 110,000 | 2.59 | 0.87 |
| video to mp3 | 110,000 | 1.24 | 1.0 |
| voice changer | 110,000 | 1.71 | 1.14 |
| webp to jpg | 90,500 | 3.86 |  |
| mov to mp4 | 60,500 | 2.08 | 1.0 |
| png to jpg | 60,500 | 3.16 |  |
| m4a to mp3 | 49,500 | 2.45 | 0.87 |
| jpg to png | 49,500 | 3.85 |  |
| heic to png | 49,500 | 1.6 | 0.94 |
| svg to png | 40,500 | 5.37 |  |
| heic to pdf | 40,500 | 1.07 | 1.08 |
| avif to jpg | 33,100 | 0.7 | 0.94 |
| wav to mp3 | 33,100 | 2.29 | 0.88 |
| unblur image | 33,100 | 1.8 |  |
| avif to png | 27,100 | 3.16 | 0.88 |
| crop video | 27,100 | 1.53 | 1.58 |
| mkv to mp4 | 22,200 | 4.38 | 0.72 |
| webm to mp4 | 22,200 | 4.48 | 0.82 |
| png to ico | 22,200 | 4.13 | 0.82 |
| photo collage maker | 22,200 | 2.58 | 1.07 |
| png to webp | 14,800 | 4.97 | 1.01 |
| unlock pdf | 14,800 | 2.35 |  |
| mp3 cutter | 14,800 | 1.32 | 0.82 |
| colorize photo | 12,100 | 2.42 | 1.22 |
| pdf to text | 9,900 | 3.64 | 0.6 |
| ogg to mp3 | 9,900 | 6.56 | 1.0 |
| avi to mp4 | 9,900 | 3.7 | 0.88 |
| rotate pdf | 9,900 | 1.15 |  |
| video upscaler | 9,900 | 3.97 | 1.36 |
| image to svg | 8,100 | 2.5 | 1.02 |
| flatten pdf | 8,100 | 5.27 | 1.14 |
| txt to pdf | 8,100 | 2.1 | 0.81 |
| video to text | 6,600 | 1.96 | 0.77 |
| flac to mp3 | 6,600 | 5.23 | 0.82 |
| jpg to webp | 6,600 | 2.33 | 0.77 |
| tiff to pdf | 6,600 | 1.37 | 1.0 |
| video enhancer | 6,600 | 2.21 | 1.0 |
| tiff to jpg | 5,400 | 1.19 |  |
| pdf to svg | 5,400 | 3.89 | 0.88 |
| add music to video | 5,400 | 2.22 | 0.77 |
| audio joiner | 5,400 | 2.61 | 1.0 |
| audio to midi | 5,400 | 1.5 | 1.14 |
| ipynb to pdf | 5,400 | 3.69 | 0.51 |
| epub to kindle | 4,400 | 1.4 | 1.15 |
| eml to pdf | 4,400 | 2.23 | 1.24 |
| restore old photos | 4,400 | 4.51 | 0.83 |
| dwg to pdf | 3,600 | 3.79 | 1.0 |
| bates numbering | 3,600 | 3.49 | 1.54 |
| wmv to mp4 | 3,600 | 2.55 | 0.93 |
| svg to pdf | 3,600 | 3.88 | 0.76 |
| pdf to markdown | 3,600 | 5.99 |  |
| photo to sketch | 3,600 | 4.28 | 0.61 |
| djvu to pdf | 2,900 | 1.61 | 0.66 |
| cr2 to jpg | 2,900 | 5.9 | 1.0 |
| psd to png | 2,900 | 2.92 | 0.87 |
| stabilize video | 2,900 | 3.08 | 0.81 |
| alt text generator | 2,900 | 6.85 | 0.94 |
| webm to gif | 2,900 | 5.01 | 0.89 |
| pdf to html | 2,900 | 2.97 | 0.92 |
| epub converter | 2,900 | 2.2 | 1.17 |
| colorize black and white photo | 2,900 | 2.65 | 0.66 |
| image to ascii | 2,900 |  | 0.89 |
| video stabilizer | 2,900 | 3.08 | 0.81 |
| slow motion video | 2,900 | 0.97 | 1.3 |
| auto captions | 2,900 | 2.93 | 1.65 |
| rtf to pdf | 2,900 | 1.55 | 0.62 |
| mobi to epub | 2,400 | 1.15 | 0.53 |
| epub to mobi | 2,400 | 2.45 | 0.66 |
| midi to mp3 | 2,400 | 3.31 | 0.93 |
| remove watermark from pdf | 2,400 | 2.72 |  |
| dng to jpg | 2,400 | 1.77 | 1.0 |
| pdf to csv | 2,400 | 2.75 | 0.56 |
| pdf to kindle | 2,400 | 8.96 | 1.26 |
| mobi to pdf | 2,400 | 4.4 | 0.61 |
| exif viewer | 2,400 | 13.01 | 0.62 |
| frame interpolation | 2,400 | 2.84 | 1.51 |
| podcast transcription | 2,400 | 5.51 | 0.89 |
| xml to json | 2,400 | 7.26 | 0.5 |
| odt to pdf | 2,400 | 1.58 | 0.82 |
| add watermark to pdf | 1,900 | 3.42 |  |
| pdf accessibility checker | 1,900 | 7.45 | 1.38 |
| pages to word | 1,900 | 2.97 | 0.76 |
| psd to jpg | 1,900 | 3.14 | 0.66 |
| cbz to pdf | 1,900 | 1.7 | 0.87 |
| cbr to pdf | 1,900 | 1.7 | 0.87 |
| subtitle generator | 1,900 | 3.26 | 0.76 |
| rar extractor mac | 1,900 | 3.86 | 1.19 |
| markdown to word | 1,900 |  | 0.7 |
| eps to svg | 1,600 | 2.7 | 0.63 |
| numbers to excel | 1,600 | 3.03 | 0.8 |
| opus to mp3 | 1,600 | 1.02 | 0.68 |
| wma to mp3 | 1,600 | 2.07 | 0.66 |
| arw to jpg | 1,600 | 4.58 | 0.89 |
| pdf to tiff | 1,600 | 2.02 | 0.83 |
| video collage | 1,600 | 2.51 | 1.06 |
| csv to json | 1,600 | 2.34 | 0.26 |
| latex to pdf | 1,600 | 0.59 | 1.22 |
| azw3 to epub | 1,300 | 0.84 | 0.84 |
| bank statement converter | 1,300 | 11.45 |  |
| gpx viewer | 1,300 | 4.01 | 1.46 |
| html to markdown | 1,300 | 9.49 | 0.57 |
| aac to mp3 | 1,300 | 4.12 | 1.0 |
| nef to jpg | 1,300 | 7.5 | 0.93 |
| pdf watermark | 1,300 | 2.21 | 0.87 |
| add text to video | 1,300 | 1.55 | 0.56 |
| unzip mac | 1,300 | 2.72 | 1.31 |
| excel to csv | 1,300 | 2.8 | 0.59 |
| json to excel | 1,300 | 5.34 | 0.48 |
| dicom viewer mac | 1,000 | 4.69 | 0.82 |
| raw to jpg | 1,000 | 1.6 | 0.8 |
| ai to svg | 1,000 | 5.34 | 0.58 |
| msg to pdf | 1,000 | 2.06 | 0.84 |
| pdf to audio | 1,000 | 3.53 | 1.0 |
| pub to pdf | 880 | 8.9 | 0.84 |
| xps to pdf | 880 | 1.5 | 0.59 |
| parquet viewer | 880 |  | 0.69 |
| stl to obj | 880 | 1.01 | 0.86 |
| bmp to jpg | 880 | 2.98 | 0.7 |
| dvd to mp4 | 720 | 3.16 | 1.14 |
| pdf metadata editor | 720 | 3.52 | 1.2 |
| vcf to csv | 720 |  | 0.6 |
| srt to vtt | 720 | 3.24 | 0.72 |
| flv to mp4 | 720 | 2.05 | 0.78 |
| pdf bookmarks | 720 | 6.16 | 1.0 |
| geotag photos | 720 | 1.77 | 0.9 |
| 7z mac | 720 |  | 1.07 |
| xml to excel | 590 | 5.62 | 0.6 |
| noise reduction audio | 590 | 3.67 | 0.77 |
| voice memo to text | 590 | 4.29 | 0.77 |
| repair mp4 | 480 | 1.34 | 0.66 |
| export apple notes | 480 | 2.5 | 1.85 |
| add bookmarks to pdf | 480 | 4.62 | 0.88 |
| contact sheet maker | 480 | 5.39 | 1.51 |
| publisher to pdf | 390 | 8.73 | 1.39 |
| pdf to pdf/a | 390 | 2.51 | 0.92 |
| pdf to pdfa | 390 | 2.51 | 0.92 |
| docx to epub | 390 | 3.14 | 1.15 |
| onenote to pdf | 390 |  | 2.41 |
| docx to markdown | 390 | 12.24 | 0.55 |
| dwg viewer mac | 320 | 5.25 | 0.96 |
| bank statement to excel | 320 | 9.23 | 0.69 |
| parquet to csv | 320 |  | 0.54 |
| gpx to kml | 320 |  | 0.71 |
| ics to csv | 320 |  | 0.51 |
| pdf to cbz | 320 |  | 1.14 |
| remove duplicates photos mac | 320 | 3.05 | 0.83 |
| pst viewer mac | 260 |  | 0.71 |
| oxps to pdf | 260 | 3.74 | 0.5 |
| open mpp file | 260 | 12.74 | 0.49 |
| iso to mp4 | 260 | 1.86 | 1.0 |
| image denoiser | 260 | 3.54 | 0.85 |
| srt editor | 260 | 2.05 | 0.77 |
| zugferd | 210 | 8.12 | 1.0 |
| key to pptx | 210 | 1.49 | 1.24 |
| mbox to pdf | 170 |  | 0.87 |
| encrypt folder mac | 170 | 0.02 | 0.81 |
| invert pdf colors | 170 | 5.91 | 0.75 |
| bates stamp pdf | 170 | 2.79 | 0.8 |
| open vsdx file | 140 | 1.4 | 1.05 |
| chm to pdf | 140 |  | 0.42 |
| dicom to jpg | 140 | 0.14 | 0.63 |
| folder compare mac | 140 |  | 0.34 |
| m4a to mp3 mac | 140 | 10.13 | 0.81 |
| dmg to iso | 140 |  | 0.46 |
| open pub file on mac | 110 |  | 0.64 |
| visio viewer mac | 110 |  | 0.81 |
| djvu reader mac | 110 |  | 0.86 |
| picture in picture video | 110 |  | 1.83 |
| vsdx to pdf | 90 | 2.16 | 0.72 |
| open pst file on mac | 90 |  | 0.69 |
| sql to csv | 90 |  | 0.44 |
| mdb viewer mac | 70 |  | 0.65 |
| wpd to docx | 70 | 0.55 | 1.94 |
| open wpd file | 70 | 14.27 | 1.38 |
| pdf page counter | 70 |  | 1.44 |
| epub to mp3 | 70 |  | 0.55 |
| pst to mbox | 50 | 11.02 | 0.49 |
| mail merge mac | 50 |  | 0.79 |
| secure delete mac | 50 |  | 0.94 |
| convert to mp3 mac | 50 | 0.52 | 0.59 |
| accdb viewer | 40 | 18.73 | 1.0 |
| fit to gpx | 40 |  | 0.88 |
| wps to docx | 30 | 3.63 | 0.62 |
| whatsapp chat to pdf | 30 |  | 3.4 |
| pdf header and footer | 20 |  | 1.4 |
| open access database on mac | 10 |  | 1.0 |
| xrechnung viewer | 10 |  | 3.0 |
| gdb to gpx | 10 |  | 0.67 |
| mpp viewer mac | 10 |  | 1.0 |
| pdf form to excel | 10 |  | 0.75 |
| winmail.dat | 0 |  |  |
| compare pdf | 0 |  |  |
