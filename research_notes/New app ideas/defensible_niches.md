# Defensible Mac app niches — what resists cloning, and where supply is still thin (Dec 2026)

Research date: 20 December 2026.

## How to read this file

- **[V]** = verified this session from a web search result (URL given). Most are search snippets, not full page reads.
- **[B]** = my background knowledge, **not checked this session**. Treat as a lead to confirm, not a fact.
- **[I]** = inference / judgement.

### Limits of this research (read first)

- The shared web-search budget ran out after about 45 searches. Planned searches that did **not** run: lawyer-on-Mac pain points, AMOS/structural-equation software, chess databases, the BaseCamp entrant's pricing, and revenue evidence for several well-known indie companies (those are marked [B]).
- Page fetches were refused by the network for every host tried (forums.garmin.com, forums.radioreference.com, www.revenuecat.com, www.indiehackers.com, community.graphisoft.com, www.schedulereader.com, app.astrobin.com, www.diyaudio.com). I stopped after that. So forum thread **dates and reply counts are mostly unconfirmed**, and quotes are from search snippets only.
- Dataset counts use keyword matching on `reports/Mac app directory list.csv` (15,761 rows). They are approximate: a zero means "no listing uses these words", not "no app exists".
- No niche below has had its market size measured. Willingness-to-pay figures are either a competitor's list price ([V]/[B] as marked) or my estimate ([I]).

---

## Part A — What makes a Mac app hard to clone

### A1. The patterns

| # | Source of defensibility | Why a weekend clone fails | Named examples |
|---|---|---|---|
| 1 | **Awkward hardware and device protocols** | Needs the physical devices, reverse-engineering, and a long tail of per-model quirks | VueScan (scanners), Cascable (cameras), MacLoggerDX (radios), MacDive (dive computers), WeatherCat (weather stations), Rogue Amoeba (audio routing at system level) |
| 2 | **File-format expertise** | Fidelity is a long tail of edge cases; users notice every miss | Dashcam Viewer, EditReady, PUB/Access/Project viewers, subtitle/caption converters |
| 3 | **Regulated or compliance work** | Rules change every year, per country; errors cost the user money; some need government approval | German/Swiss/Italian invoicing apps, tax apps, PDF/UA checkers |
| 4 | **Deep knowledge of one profession** | The spec lives in practitioners' heads, not on the web | QLab and Lightwright (theatre) [B], LogTen (pilots) [B], TranscriptPad (litigators), CodeKit's "professional tools" thesis [V] |
| 5 | **Pro media workflows** | Deliverable specs, colour, timecode, codecs; buyers are businesses | Hedge and the tools it bought [V], Rogue Amoeba [V], Ecamm [B] |
| 6 | **Data or content that must be maintained** | Value is the upkeep (device lists, code lists, databases), not the code | VueScan's 7,400 scanner list [V], frequency/driver databases, tax tables |
| 7 | **Sold to businesses / institutions** | Purchase is a budget line, churn is low, free alternatives are not trusted | ScheduleReader at $324/yr [V], OsiriX MD [B] |
| 8 | **Scientific / academic depth** | Correctness must be provable; citations lock users in | CrystalMaker, Bookends, Wizard, SnapGene [all B] |

Counter-pattern [V]: consumer utilities do earn, but small and fragile. Reported figures: a menu-bar display controller at about $1,500/month and a portfolio of niche utilities at about $6,000/month (2023 profile), with founders noting free competitors appearing. Source: https://www.starterstory.com/stories/displaybuddy and https://www.goodreads.com/author_blog_posts/24013275-niche-mac-apps-earn-him-6-000-month

Dataset confirmation [V, approximate]: menu-bar keyword 1,989 listings; clipboard 117; transcription 104; screen recording 63; window management 34. Against that: PDF accessibility 0; e-invoicing terms 0; Uniden/scanner radio 0; thermal imaging 0 relevant; speaker design 2; swim meet 0 relevant; Primavera/XER 0; DICOM 5; weather station 2; dive log 5.

### A2. Evidence, company by company

**Verified this session**

- **VueScan (Hamrick Software)** — scanner drivers. Two people (father and son). First release 1998. "Reverse engineered over 7400 scanners". About 600,000 users (company figure, 2020). Founder said about US$3M/year in licence sales **in 2011**; no newer figure found. Pattern 1 + 6. https://www.hamrick.com/about-vuescan.html · https://en.wikipedia.org/wiki/VueScan · https://silvergrainclassics.com/en/2025/02/vue_scan/
- **Rogue Amoeba** — Mac audio tools. Founded 2002, about a dozen staff, "well into its third decade" (Jan 2026 status report). No revenue published. Pattern 1 + 5. https://weblog.rogueamoeba.com/2026/01/15/rogue-amoebas-2026-status-report/ · https://weblog.rogueamoeba.com/2025/01/10/2025-status-report/
- **Bare Bones (BBEdit)** — commercial since 1993, founder still leads development. https://www.macworld.com/article/3327502/macs/mac-indy-apps-thrived-for-more-than-25-years.amp.html
- **Cascable** — pro camera tethering/control for Canon, Nikon, Sony, Fujifilm. Described as an 11-year indie business (podcast May 2026). $99 non-subscription option. Paid-to-free ratio reported about 25%. Its camera SDK let the developer ship a Mac webcam app in three weeks during the pandemic, which "saved the company". Pattern 1. https://www.revenuecat.com/blog/growth/daniel-kennett-cascable-studio-launched-podcast-2026 (secondary source; page fetch refused)
- **CodeKit** — developer states the one niche where people still pay is "professional tools; custom, highly specialized software that helps one industry of professionals do their job". Pattern 4. https://www.starterstory.com/bryan-jones
- **Teleprompter Pro** — "never, ever had a day of zero revenue", even in years with few updates. https://www.revenuecat.com/blog/growth/joe-allen-teleprompter-pro-launched-podcast-2026
- **Hedge** (pro video offload) — raised $3M in 2021 and bought small workflow tools: Divergent Media assets (EditReady, ScopeBox), PostLab, Mimiq (2022). EditReady still shipping (v26.2, June 2026). Shows there is an **exit market** for small pro-media tools. Pattern 5. https://www.newsshooter.com/2021/07/28/hedge-raises-3m-in-investment-capital/ · https://blog.hedge.video/hedge-ibc-2022 · https://fcp.co/final-cut-pro/articles/2493-new-funding-new-acquisition-and-new-advisors-for-hedge
- **A Git client** bootstrapped to 7-figure ARR and acquired (Indie Hackers post title; product name not visible in the snippet). Pattern: developer tool. https://www.indiehackers.com/post/UULRo7cgvUFDtMhf9XXw
- **Sensei (Cindori)** — solo Mac developer reports $300,000 revenue. Utility, but hardware-adjacent (sensors, SSD health). https://www.indiehackers.com/post/i-grew-my-revenue-to-300-000-as-a-solo-indie-mac-developer-ama-c200c97cfc
- **Slopes** (iPhone ski tracker) — $1M ARR bootstrapped; data + sensor domain. https://www.revenuecat.com/blog/growth/slopes-from-indie-side-hustle-to-1m-in-arr-and-an-apple-design-award
- **ScheduleReader for Mac** — a viewer for one enterprise file format (Primavera XER) priced at **$324/year**. Pattern 2 + 7. https://www.schedulereader.com/xer-project-reader-for-mac/
- **Long-lived hardware companions still listed in the dataset with real prices** [V from dataset]: WeatherCat $53.49, WeatherSnoop $69, Dashcam Viewer $35, MacLoggerDX, MacDive, Miele-LXIV $29.99 (DICOM), AstroImager/AstroTelescope/AstroDSLR $19.99 each. Presence and price only; no revenue data.

**Background knowledge, not checked this session [B]**

- MoneyMoney (German banking protocols FinTS/EBICS; solo developer), GrandTotal (invoicing with per-country rules), Glyphs (font editor), QLab (theatre show control), Lightwright (lighting paperwork, single author for decades), LogTen (pilot logbook with aviation-authority formats), OnSong and forScore (musicians), Ecamm Live, Photo Mechanic (photojournalist ingest), PTGui, LRTimelapse, Negative Lab Pro, OsiriX MD (regulated medical viewer, subscription), SnapGene (acquired), Markzware (Quark/InDesign conversion), iMazing (iOS device protocols), LuckGrib (marine weather), CrystalMaker, Bookends, Wizard.
- All fit patterns 1–8. I could not fetch revenue for any of them this session.

### A3. What this means for picking a niche [I]

A niche is worth entering when at least two of these hold:
1. The hard part is **not code** (a device, a format, a rule book, a trade).
2. There is a **date** that forces purchase (regulation, end-of-life, Rosetta removal).
3. The buyer is **spending work money**.
4. A free open-source leader does **not** already exist. (Where one does — DMR radio, DICOM, IFC, karaoke, DCP — skip.)

A warning from this session's own results: **niches that can be served by wrapping one open-source library are already filling.** New App Store entries (2025–26 IDs) turned up for IFC viewing, DICOM viewing, court bundles, e-invoicing and label printing. A library wrapper is not a moat. The moat has to be the upkeep, the hardware, or the approval.

---

## Part B — Niches

### B0. Three dated demand drivers (all verified)

**1. Rosetta removal — macOS 28, expected autumn 2027.**
Apple said Rosetta 2 stays through macOS 27; macOS 28 keeps only a reduced version for some old games. macOS 26.4 began warning users (Feb 2026); the current macOS lists apps that will stop working (Settings › General › About › Intel-Based Apps). Every abandoned Intel-only pro app becomes a replacement sale with a deadline.
https://www.macrumors.com/2025/06/10/apple-to-phase-out-rosetta-2/ · https://9to5mac.com/2026/02/16/macos-26-4-will-notify-users-of-rosetta-2-discontinuation/ · https://appleinsider.com/articles/26/06/12/how-and-when-macos-will-finally-stop-support-for-intel-apps · https://eclecticlight.co/2026/03/14/how-to-survive-the-loss-of-rosetta/
No public list of doomed apps was found. **Building that list is the single most useful next research step** [I].

**2. E-invoicing and tax digitalisation.**
- Germany: receiving required since Jan 2025. Issuing from **1 Jan 2027** (turnover above €800,000) and **1 Jan 2028** (everyone; small-business "Kleinunternehmer" exempt from issuing). Decentralised: an emailed ZUGFeRD/XRechnung file is enough. https://omr.com/de/reviews/contenthub/e-rechnungspflicht-2027-2028 · https://www.truecommerce.com/de/blog/e-invoicing-germany-timeline-deadlines/
- France: live 1 Sept 2026 (receive: all; issue: large/mid). SMEs issue from **Sept 2027**. Goes through certified platforms, so a desktop app cannot do it alone. https://www.taxually.com/blog/e-invoicing-mandates-by-country-2026
- Belgium: all VAT businesses since Jan 2026 via Peppol. Poland: KSeF phased Feb/Apr 2026, micro-enterprises Jan 2027 (sources disagree on some dates). https://www.fiskaly.com/blog/e-invoicing-mandates-in-europe-2026
- Spain Verifactu: **1 Jan 2027** companies, **1 Jul 2027** self-employed. Two later press reports claim further delay (to Oct 2027 / Oct 2028). **Unresolved — check the official gazette.** https://www.holded.com/es/blog/hacienda-retrasa-entrada-vigor-verifactu · https://emprendedores.es/gestion/aplazamiento-verifactu-2028/
- UK Making Tax Digital for Income Tax: started **6 Apr 2026** above £50,000 (864,000 people); **Apr 2027** above £30,000; **Apr 2028** above £20,000. HMRC supplies no software. https://www.gov.uk/government/news/act-now-864000-sole-traders-and-landlords-face-new-tax-rules-in-two-months · https://www.gov.uk/guidance/use-making-tax-digital-for-income-tax/introduction

**3. Accessibility law.**
- US ADA Title II web rule: deadlines extended by one year on 20 Apr 2026. Now **26 Apr 2027** (public bodies serving 50,000+) and **26 Apr 2028** (smaller). WCAG 2.1 AA unchanged. A parallel health-department rule moves to May 2027/2028. https://www.federalregister.gov/documents/2026/04/20/2026-07663/extension-of-compliance-dates-for-nondiscrimination-on-the-basis-of-disability-accessibility-of-web · https://er.educause.edu/articles/2026/6/doj-and-hhs-extend-web-accessibility-deadlines-to-2027-2028
- European Accessibility Act applied from 28 June 2025 [B].
- Not confirmed this session: exactly how posted PDFs are treated under the US rule.

**Also dated:** Microsoft Publisher support ended October 2026 (13 Oct per Microsoft; some notices say 1 Oct). https://support.microsoft.com/en-us/publisher · https://computerworld.com/article/4224008/microsoft-is-pulling-the-plug-on-publisher-what-now.html
GS1 "Sunrise 2027" (2D barcodes at checkout by end 2027) is **voluntary** and 1D barcodes stay. https://www.packagingdive.com/news/gs1-sunrise-2027-adoption-pack-expo/872821/

---

### B1. The niches (26)

Format: user · today · demand evidence · Mac options · why hard to clone · willingness to pay · 6–8 week first version.

#### Tier 1 — thin supply, real barrier, feasible for two people

**1. PDF accessibility checker and fixer (PDF/UA, WCAG) — "PAC for Mac"**
- User: designers, agencies, university and local-government staff who publish PDFs; accessibility consultants.
- Today: the standard free checker, PAC, is Windows-only [V]. Mac users are sent to a web checker (axesCheck), a command-line validator (veraPDF, no fixing), or Acrobat Pro at $19.99/month [V].
- Demand: US deadlines Apr 2027 / Apr 2028; EU act in force; several US university pages tell staff to use PAC and note the Mac gap. https://www.taftcollege.edu/about/accessibility/guides/pdf/pac · https://tlos.vt.edu/tools/pac.html · https://venngage.com/blog/pac-accessibility-checker/ (2026)
- Mac options: none native found. Dataset: 0 matches. PDFix Desktop may have a Mac build [B, unchecked].
- Hard to clone: ISO 14289 and the Matterhorn Protocol's failure conditions; PDF/UA-2 now arriving; buyers need results that match PAC and stand up in an audit. veraPDF (open source) can be the engine, so the **checker alone is clonable**; the fixer (tag tree editing, reading order, table headers, alt text) is not.
- Pay: [I] $99–249/year per seat; institutions buy in tens. Reference points: Acrobat about $240/year [V].
- First version: drag in PDFs → pass/fail by checkpoint in plain language → screen-reader preview of reading order → batch report (PDF/CSV) for a whole folder or site export. Fixes in v1: title, language, tab order, alt text for figures. Tag-tree editor later.
- Check before building: veraPDF licence terms for bundling; whether PDFix already covers Mac well.

**2. Thermal image analysis and reporting**
- User: home and building inspectors, electricians, energy auditors, HVAC, electronics repair.
- Today: FLIR Tools desktop was discontinued (end of life Dec 2023, no reinstall); FLIR support reportedly told a Mac user to use a virtual machine. Third-party viewers for TOPDON/InfiRay are Windows apps; vendor Mac entries are iPhone/iPad apps. https://flir.com/products/flir-tools · https://eevblog.com/forum/thermal-imaging/flir-tools-for-mac-and-similar-softwares-for-mac-os · https://apps.microsoft.com/detail/9n0x5c7dwhff
- Demand evidence: forum thread above (date unconfirmed). Thin — this is the weakest-evidenced Tier 1 item.
- Mac options: none native found. Dataset: 0 relevant. Whether FLIR's replacement suite runs on Mac was **not confirmed** ([B]: Windows only).
- Hard to clone: each brand stores temperature data differently inside the image; emissivity/reflected-temperature maths; report formats differ by trade.
- Pay: [I] $79–149/year or $199 once; it is a work tool that produces the client deliverable.
- First version: open FLIR radiometric JPEGs → spot/area/line measurements, palette and range, emissivity → branded PDF report with paired visible photo. Add HIKMICRO and TOPDON formats next. No camera needed to start; sample files are public.

**3. Garmin BaseCamp successor (trip planning and device library)**
- User: motorcycle tourers, overlanders, hikers with Garmin handhelds and zūmo/Montana/GPSMAP units. Older, used to paying for gear.
- Today: BaseCamp for Mac still runs under Rosetta; Garmin has said no further versions are planned; forum thread titled "The end is nigh for BaseCamp Mac users". https://forums.garmin.com/apps-software/mac-windows-software/f/basecamp-mac/434619/the-end-is-nigh-for-basecamp-mac-users · https://en.wikipedia.org/wiki/Garmin_BaseCamp · https://gpstraining.co.uk/blogs/news/garmin-basecamp-mac-alternative
- Deadline: macOS 28, autumn 2027.
- Mac options: one new native entrant ("Trailshelf", promoted by its developer in that thread; price and depth not checked — search budget ran out). Garmin's suggested path is Connect + Express for GPX transfer. Web planners exist [B]. Dataset: 23 listings mention Garmin/GPX, mostly fitness and GPX viewers.
- Hard to clone: Garmin's GPX extensions (shaping vs via points, trip files), per-device behaviour, importing a user's 15-year BaseCamp library, reading Garmin's own map files.
- Pay: [I] $49–79 once or $29/year.
- First version: import BaseCamp library → folders/lists of waypoints, routes, tracks → route editing on Apple/OSM maps → send to device with correct Garmin extensions for 5–6 popular units. Reading Garmin maps comes later.
- Risk: one competitor is already in; Garmin could ship its own.

**4. German e-invoice tool for people who do not want a new invoicing system**
- User: freelancers and small firms who invoice from Pages, Word, Numbers or an old app.
- Today: must issue structured invoices from 2027/2028 and already must be able to receive, read and archive them.
- Demand: mandate dates above; German Apple press covers each new Mac tool. https://www.ifun.de/invoiceviewer-1-0-mac-app-verwaltet-neuen-rechnungs-standard-238499/ · https://www.ifun.de/easyinvoice-fuer-den-mac-rechnungen-zeiterfassung-und-pdfs-ohne-cloud-281205/
- Mac options: **filling.** EasyInvoice (€4.99/week, €99/year or €199 once), Rechnung Direkt ($24.99 once), InvoiceViewer, plus established invoicing apps [B]. Dataset: 38 invoicing listings, 0 mentioning the German formats.
- Hard to clone: format versions and code lists change about twice a year (ZUGFeRD 2.4 → 2.5 in June 2026 per one vendor; XRechnung 3.0.x); validation must match the official validator; German-language support; archiving rules. Open-source libraries make a basic version easy, so the moat is upkeep and trust, not the first release.
- Pay: [I] €39–79 once or €29/year. Volume market.
- First version: (a) drop any PDF invoice + fill a short form → valid ZUGFeRD PDF; (b) open/validate/explain incoming e-invoices; (c) searchable archive folder.
- Risk: full invoicing apps are adding this as a feature. The narrow converter/inbox angle is the only open part.

**5. Uniden scanner manager (replacement for the Windows-only "Sentinel")**
- User: scanner-radio hobbyists, storm spotters, volunteer fire/EMS, news desks with SDS100/SDS200/BCD436HP/BCD536HP.
- Today: Sentinel (database and firmware updates, favourites lists) is Windows-only; Mac owners run a virtual machine or buy a cheap PC. Threads span roughly a decade. https://forums.radioreference.com/threads/sentinel-software-for-mac.298160 · https://forums.radioreference.com/threads/sentinel-windows-requirement.485797/latest · https://forums.radioreference.com/threads/updates-via-macbook.495245/latest · https://wiki.radioreference.com/index.php/Sentinel_(Uniden_software)
- Mac options: one free remote-control app (not an updater). Dataset: 0.
- Hard to clone: undocumented file formats on the scanner's SD card, firmware update procedure, database source and its licensing.
- Pay: [I] $39–59 once. Windows third-party tools sell around $50 [B].
- First version: read/write favourites lists on the SD card, edit systems/departments/channels, import from a frequency database the user already subscribes to, zip-code/location filters. Firmware and full-database update second.
- Risk: small market; **legal check needed** on redistributing Uniden's database and firmware.

**6. Microsoft Publisher file rescue (.pub → PDF / editable)**
- User: schools, churches, clubs, small businesses, print shops, and anyone on a Mac sent a .pub.
- Today: Publisher ended Oct 2026. Microsoft's own bulk-conversion script needs a working Publisher install. "Most other desktop publishing software can't open PUB files" (Computerworld). Universities are publishing migration notices. https://www.mun.ca/cio/news-articles/microsoft-publisher-end-of-life-in-october-2026-preparing-your-files-and-choosing-alternatives.php · https://kb.wisc.edu/helpdesk/164232
- Mac options: two App Store apps at $29.99 (view/convert) and $49.99 (edit), listings date from 2015–16; LibreOffice opens .pub "with a few errors in formatting"; online converters. https://apps.apple.com/us/app/id1012365109 · https://apps.apple.com/us/app/id1047572879 · https://discussions.apple.com/thread/255022755 — Dataset: 13 "Publisher" matches, mostly unrelated publishing apps.
- Hard to clone: fidelity. An open-source reader exists [B], so a basic converter is easy; matching fonts, text flow, mail-merge fields and master pages is the long tail.
- Pay: [I] $29–39 once for individuals; $199+ for a batch/site licence. One-off need, so plan for a wave, not a subscription.
- First version: batch folder → PDF with a fidelity report per file (missing fonts, unsupported objects) → export text and images for rebuilding. Editable export (to Pages/Word/IDML) second.

**7. Primavera P6 (.xer) schedule viewer and comparer**
- User: construction managers, owner's reps, claims consultants, architects sent a contractor's schedule.
- Today: P6 has no Mac version; virtual machine or web edition. https://www.projectmanager.com/?p=85946
- Mac options: one native viewer at **$324/year** [V]; browser viewers; nothing in the dataset.
- Hard to clone: critical-path scheduling knowledge, baseline comparison, what claims analysts need. A mature open-source parser exists [V mention: MPXJ], so parsing is not the moat.
- Pay: $99–199/year is plausible against a $324 incumbent [I].
- First version: open XER and Microsoft Project files → Gantt, activity table, filters, critical path → compare two schedule updates and list what changed → PDF/Excel export.

#### Tier 2 — real gap, but one factor is weak

**8. UK Making Tax Digital app for sole traders and landlords (Mac + iPhone)**
- 864,000 people from Apr 2026; more in 2027 and 2028 [V]. HMRC gives no software [V].
- Crowded with web products and bank-bundled tools [B]. Barrier is HMRC production approval, which also slows clones.
- Pay [I]: £5–10/month. First version: bank-CSV import, income/expense categories for one trade and for rental property, quarterly submission. Approval timeline is the risk; start the HMRC process in week 1.

**9. Spain Verifactu invoicing for the self-employed**
- Date 1 Jul 2027 with unresolved reports of delay [V]. Free government app exists [V]. No Mac-specific product surfaced in search. Needs Spanish-language support and tax knowledge. Only for a team with a Spanish speaker.

**10. Broadcast caption/subtitle converter and spec checker**
- User: freelance subtitlers, post houses, video editors delivering to broadcasters and streamers.
- Today: the reference tool is Windows-first; Mac users fall back on Jubler/Aegisub or a costly broadcast suite. https://alternativeto.net/software/subtitle-edit/about · https://alternativeto.net/software/captionmaker
- Dataset: 50 subtitle/caption listings (mostly AI transcription), **0** naming broadcast formats.
- Hard to clone: binary broadcast formats, caption encoding rules, each broadcaster's delivery spec.
- Risk [B]: the free reference tool is being rewritten cross-platform. Check its Mac status first.
- First version: convert among the 8–10 pro formats; check against named delivery specs (reading speed, line length, timing, safe area); batch.

**11. Loudspeaker box and crossover design**
- User: DIY speaker builders, car-audio installers.
- Evidence: forum reviewer — "virtually no software in the Mac ecosphere to design speaker enclosures"; the full Windows tool needs a virtual machine. https://www.diyaudio.com/community/threads/winisd-alternatives.386462/ · https://www.diyaudio.com/community/threads/free-crossover-and-box-design-software-for-macs.336586
- Mac options: SpeakerCalc; one Mac/iOS app described as "close, but buggy". Dataset: 2.
- Hard to clone: acoustics maths, a maintained driver database, measurement-file import. Pay [I]: $29–59; hobby budgets.

**12. Deposition transcript (.ptx) viewer**
- No native Mac reader; lawyers used Wine; one online converter shut down [V, but sources are 2014–15]. https://discussions.apple.com/thread/251586030 · https://nathan-chaney.squarespace.com/blog/2015/5/14/how-to-read-ptx-transcript-files-on-your-mac-yosemite-update
- An iPad/Mac litigation suite covers transcripts at a high price [B]. Format is proprietary; feasibility unknown. High pay per user, tiny market.

**13. Astrophotography capture and sequencing**
- The leading sequencer is Windows-only; Mac users have one small vendor's $20–25 apps, a hardware box, and an early open-source project. https://alternativeto.net/software/n-i-n-a- · https://app.astrobin.com/forum/topic/258446 · https://cloudmakers.eu/
- Strongest hardware moat on this list, and the least feasible in 6–8 weeks: needs cameras, mounts, focusers to test. Only for a team that already owns the gear.

**14. Swim-meet management**
- The standard product "is not compatible with Mac" (vendor FAQ). https://support.activenetwork.com/hytekswimming/articles/en_US/Article/Hy-Tek-Frequently-Asked-Questions
- Web rivals exist and a new App Store "Meet Manager" appeared in 2026. Needs timing-console integration and federation file formats. Seasonal, volunteer buyers.

**15. Construction takeoff / PDF measurement**
- Bluebeam ended Mac development in 2019–20; still a common complaint. https://architosh.com/2019/03/exclusive-bluebeam-dropping-mac-platform-pushing-saas-model-instead · https://machow2.com/bluebeam-for-mac
- **Filling:** several native and web entrants in 2025–26, including a Mac-native markup tool aimed at Bluebeam and a free flooring takeoff app in the dataset. https://www.aecplustech.com/blog/notch-mac-native-pdf-markup-tool
- Only viable as a single-trade tool (e.g. one trade's takeoff + pricing).

**16. GS1 2D barcode / Digital Link label tool** — date is voluntary; 50 barcode apps in the dataset; real need is product data, not printing [V]. Weak.

**17. Event photo printing (hot folder) for dye-sub printers** — vendor Mac utility exists; panoramic prints Windows-only [V]. https://imagingspectrum.com/blog/2018/05/printing-panoramic-on-windows-and-mac-operating-systems/ Narrow add-on, old source.

#### Tier 3 — checked and rejected (already served, or free leader exists)

- **18. IFC/BIM viewer** — native free viewer, a new paid App Store viewer with clash checks, and others. https://apps.apple.com/app/id6758959860
- **19. DICOM viewer** — at least three new native apps plus a free open-source one. https://apps.apple.com/app/donut-viewer/id6760779346
- **20. Court bundle builder** — new native App Store app plus web incumbents. https://apps.apple.com/app/id6780907186
- **21. Label printers (Niimbot/Phomemo/thermal)** — vendor app runs on Apple-silicon Macs; third-party apps and a menu-bar tool exist. https://apps.apple.com/app/id6770170821
- **22. DMR radio programming** — free open-source app covers Mac. https://github.com/hmatuschek/qdmr
- **23. Karaoke hosting** — three current options including a free one. https://www.github.com/OpenKJ/OpenKJ
- **24. DTF garment print RIP** — an enterprise vendor ships native Mac; needs printers to develop. https://www.caldera.com/best-dtf-rip-software-for-mac/
- **25. Game-controller configurators** — the main vendor's Mac app caught up in 2025. https://www.notebookcheck.net/8BitDo-s-macOS-software-adds-support-for-Ultimate-2-Ultimate-2C-and-more.1045152.0.html

#### Leads not researched (search budget ran out) [B — unverified]

- **26a.** Graphical structural-equation modelling (the standard tool has no Mac version; students ask constantly).
- **26b.** Document comparison / metadata scrubbing for Mac-based lawyers.
- **26c.** Chess database (the dominant product is Windows-only).
- **26d.** Sailing race navigation (dominant product Windows-only).
- **26e.** Vehicle diagnostics for specific makes (Windows-only tools; needs cars and adapters).
- **26f.** German small-business bank protocols (EBICS) and club management with SEPA direct debit.
- **26g.** Dictation file formats and foot-pedal transcription (shrinking due to AI transcription).

---

## Ranking — top 10

Scores are my judgement [I], 1–5 each. Demand = strength of evidence found, not market size.

| Rank | Niche | Demand evidence | Defensibility | Feasibility (2 people, 6–8 wks) | Product | Deadline |
|---|---|---|---|---|---|---|
| 1 | PDF accessibility checker/fixer | 4 | 4 | 4 | 64 | Apr 2027 / Apr 2028 (US); EU in force |
| 2 | BaseCamp successor | 5 | 4 | 3 | 60 | autumn 2027 |
| 3 | German e-invoice converter/inbox | 5 | 3 | 4 | 60 | 1 Jan 2027 / 1 Jan 2028 |
| 4 | Thermal image analysis | 3 | 4 | 4 | 48 | none |
| 5 | Publisher file rescue | 4 | 3 | 4 | 48 | passed Oct 2026 — wave is now |
| 6 | Uniden scanner manager | 4 | 4 | 3 | 48 | none |
| 7 | P6/XER schedule viewer | 3 | 3 | 4 | 36 | none |
| 8 | UK MTD income-tax app | 5 | 3 | 2 | 30 | Apr 2027, Apr 2028 |
| 9 | Broadcast caption converter/checker | 3 | 4 | 3 | 36* | none |
| 10 | Loudspeaker design | 3 | 3 | 3 | 27 | none |

\* Ranked below 8 despite the higher product because of the unverified risk that the free reference tool is going cross-platform.

Ties at 60 and 48 are ordered by how thin current Mac supply is.

### What I would do next
1. Open the blocked forum threads by hand to confirm dates and volume for niches 2, 3 and 5 (hosts listed at the top need allowing).
2. Build the list of Intel-only Mac apps with no Apple-silicon build. That list is a ready-made map of 2027 replacement demand.
3. For rank 1, spend two days on a spike: bundle the open-source validator, run it on 50 public-sector PDFs, compare against PAC results.
4. For rank 2, check the new entrant's price and feature depth before committing.
