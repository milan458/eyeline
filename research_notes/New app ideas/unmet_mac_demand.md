# Unmet Mac demand, December 2026

Research date: 20 December 2026. Question: what are Mac users asking for in 2026 that existing apps do not deliver well?

## How to read this file

**Evidence quality is snippet-level throughout.** Every page fetch was refused by the session's network (reddit.com, hn.algolia.com and mjtsai.com all failed), so nothing below was read in full. Each finding rests on web-search result titles and the search tool's summary of the result snippets. Consequences:

- No Reddit or Hacker News thread was read directly. Reddit evidence is close to nil; searches for r/macapps "is there an app" threads returned only roundups and a Telegram mirror of r/macapps. Treat "how often repeated" as a count of distinct threads and outlets that surfaced in search, not a measured frequency.
- Upvote and reply counts were not visible anywhere. Where a thread runs to several pages, that is noted as the only size signal available.
- The web-search budget ran out after about 75 queries. Topics that were planned but not searched are listed at the end.
- "Verified" below means "a search snippet from a named source says this". "Inferred" means my own reasoning or background knowledge, not checked this session.

Platform facts that came out of the searches and frame everything else:

- macOS 27 is "Golden Gate", released 14 September 2026, Apple silicon only. It removes AFP and Boot Camp and does not preinstall Rosetta. ([MacRumors, 24 Sep 2026](https://www.macrumors.com/2026/09/24/macos-golden-gate-features-removed/), [Eclectic Light, 25 Jun 2026](https://eclecticlight.co/2026/06/25/deprecations-and-removals-from-golden-gate/))
- macOS 28 (expected autumn 2027) is where Intel apps under Rosetta stop opening, except some older games. Sources disagree on whether macOS 27 already breaks some things; the better-supported reading is that 27 still runs Intel apps after Rosetta is reinstalled. ([Six Colors, Aug 2026](https://sixcolors.com/post/2026/08/preparing-for-next-years-rosetta-2-demise/), [Macworld](https://www.macworld.com/article/3063982/apple-ends-rosetta-support-macos-28.html))
- macOS 27 reversed Tahoe's menu-item icons, so some Tahoe complaints have already been answered by Apple. ([MacRumors, 11 Jun 2026](https://macrumors.com/2026/06/11/macos-27-golden-gate-menu-items/))

---

## Findings

Clone difficulty: easy / medium / hard, with the reason.

### A. The Rosetta cliff (macOS 28, autumn 2027)

**1. Legacy printers, scanners and label printers whose only driver is Intel code.**
- Need: keep a working device alive after Rosetta goes, without buying new hardware.
- Evidence (verified, snippet): Rosetta Check's database tracks 33,387 Intel-only apps across 7,656 Macs, and its Q3 2026 report found Intel printer drivers on 57% of those Macs ([rosettacheck.com](https://rosettacheck.com/), vendor's own figures). Vendor notices from [Epson](https://www.epson.eu/en_EU/faq/KA-02107) and [Fujifilm](https://www.fujifilm.com/fb/ja/support/defacto/notes/20260909-mac2027-softwareupdate). Press: [Macworld](https://www.macworld.com/article/3283142/if-your-old-printer-stopped-working-with-macos-27-theres-an-easy-fix.html), [Macwelt](https://www.macwelt.de/article/3284662/macos-27-probleme-drucker-loesung.html), [ChannelPartner](https://www.channelpartner.de/article/4248932/macos-27-verursacht-probleme-mit-alten-druckern.html). User threads: [Apple Communities DE](https://communities.apple.com/de/thread/256377291), [Canon forum, 7 Jun 2026, asking for native LBP623cdw drivers](https://community.usa.canon.com/t5/Printer-Software-Networking/please-provide-the-apple-silicon-native-drivers-for-LBP623cdw/m-p/598261). Enterprise print vendors are publishing guides ([PaperCut](https://www.papercut.com/kb/Main/macos-rosetta-transition-end-of-life/)).
- Repetition: high. At least 10 independent sources in one query.
- Today: reinstall Rosetta (works on 27 only), re-add the printer as AirPrint, or Preview's driverless scan. "Dedicated scanners without updated drivers are the hard case."
- Clone difficulty: hard. Needs native reimplementation of device protocols. Inferred: VueScan already does this for scanners; nobody surfaced doing it for non-AirPrint printers.
- Note: auditing which apps will break is already saturated (Rosetta Check, [Rosetta Radar, free, Sep 2026](https://www.mactech.com/2026/09/24/ast-ware-arts-launches-rosetta-radar-a-free-mac-utility-that-finds-the-apps-that-will-stop-working/), CheckApps, plus Apple's own list in System Settings). Do not build another checker.

**2. Garmin BaseCamp for Mac has no future.** Strongest single stranded user base found.
- Need: offline route and waypoint planning with a library, transferred to Garmin GPS units.
- Evidence (verified, snippet): Garmin forum thread ["The end is nigh for BaseCamp Mac users"](https://forums.garmin.com/apps-software/mac-windows-software/f/basecamp-mac/434619/the-end-is-nigh-for-basecamp-mac-users) (at least 3 pages); a Garmin forum reply says "No, there is no plan to allow Basecamp to become compatible with Apple silicon"; ["Basecamp upgrade for Apple Silicon"](https://forums.garmin.com/apps-software/mac-windows-software/f/basecamp-mac/444467/basecamp-upgrade-for-apple-silicon); ["Garmin Express cannot be installed on macOS 27 Golden Gate"](https://forums.garmin.com/apps-software/mac-windows-software/f/garmin-express/444180/garmin-express-cannot-be-installed-on-macos-27-golden-gate); [Apple Communities DE](https://communities.apple.com/de/thread/256323299). A macOS 26.4.1 warning told users BaseCamp will stop working.
- Today: one indie entrant, Trailshelf (native, imports the BaseCamp library, routes on Apple Maps). Stated gaps: cannot read Garmin's purchased maps or BaseCamp's internal maps, no MTP devices yet (GPSMAP 65/66, fēnix). Otherwise web planners plus GPX export.
- Clone difficulty: medium-hard. Garmin map formats and device transfer (MTP, FIT/GPX quirks) are the moat. One competitor already has a head start.

**3. Intel-only audio plug-ins (AU, VST2).**
- Evidence (verified): [Gearnews](https://www.gearnews.com/apple-rosetta-2-macos-27-golden-gate-tech/), [Mac Observer on Native Instruments and Focusrite saying wait](https://www.macobserver.com/news/macos-27-golden-gate-musicians-native-instruments-focusrite-say-wait/), [Source Elements](https://support.source-elements.com/source-elements/apple-phasing-out-rosetta), [Travsonic](https://www.travsonic.com/apple-ending-rosetta-2-support/). Apple's release notes say Intel plug-ins may not appear in the Settings list.
- Opportunity: inferred to be nil for software. Without Rosetta there is nothing to bridge to. A plug-in inventory that finds Intel-only bundles the system list misses is feasible but small, and Rosetta Check partly does it.
- Clone difficulty: easy for the inventory; impossible for a real fix.

**4. SketchUp Make 2017 (last free desktop SketchUp) is Intel-only.**
- Evidence (verified): [SketchUp forum, Rosetta thread](https://forums.sketchup.com/t/sketchup-2017-on-apple-silicon-rosetta/220340), repeated "can I still download Make" threads ([1](https://forums.sketchup.com/t/sketchup-make-available/349981), [2](https://forums.sketchup.com/t/can-you-download-sketchup-make-2017-still-without-needing-a-plan/210777)), [Fine Woodworking forum](https://finewoodworking.com/forum/which-version-of-sketchup). Users report it already unstable on Apple silicon.
- Today: SketchUp Free (web), paid SketchUp, Blender. A free parametric furniture tool, BenchUp, surfaced.
- Clone difficulty: hard (3D modeller). Narrower "woodworker's furniture and cut-list designer" is medium.

**5. Finale users (discontinued August 2024, support ended August 2025).**
- Evidence (verified): [MakeMusic announcement](https://finalemusic.com/blog/end-of-finale-new-journey-dorico-letter-from-president/), [TidBITS](https://tidbits.com/2024/08/31/finales-finale/). Last officially compatible macOS is 14 Sonoma. The $149 Dorico crossgrade left the MakeMusic store on 23 July 2026 ([Scoring Notes](https://www.scoringnotes.com/news/makemusic-to-stop-selling-dorico-crossgrade/)).
- Unmet part (inferred): once Finale no longer runs, .musx archives can only be opened by apps that import them. MuseScore publishes a [Finale conversion guide](https://musescore.org/en/finale-to-musescore). A standalone batch .musx to MusicXML/PDF archiver was not seen.
- Clone difficulty: hard (proprietary format), market shrinking.

### B. Things Apple removed or broke

**6. Launchpad removal (Tahoe).** Highest raw complaint volume found, but already saturated.
- Evidence (verified): Apple Communities threads running 5 to 10 pages ([Missing Launchpad](https://discussions.apple.com/thread/256138130?page=5), [Unworkable and time-consuming](https://discussions-jp-prz.apple.com/thread/256136542), [Tahoe removed Launchpad folders](https://discussions-kr-prz.apple.com/thread/256138531)), [Apple developer forum request](https://developer.apple.com/forums/thread/801089), [Macworld](https://www.macworld.com/article/2935424/a-love-letter-to-the-loss-of-launchpad-on-my-mac.html), [9to5Mac](https://9to5mac.com/2025/09/15/launchpad-macos-tahoe-26-alternative/). Some users stayed on Sequoia over it.
- Today: Launchie, AppHub, App Grid, LaunchPad+ and others. Do not enter.

**7. Time Capsule and AFP removed.**
- Evidence (verified): [MacRumors, 16 Sep 2026](https://macrumors.com/2026/09/16/macos-27-ends-time-machine-backups-time-capsule), Apple Communities thread of 5+ pages ([link](https://discussions.apple.com/thread/256113734?page=5)), ["Time Capsule replacement options"](https://discussions.apple.com/thread/256240590).
- Today: buy an SMB NAS, or repurpose an old Mac as a Time Machine destination.
- Opportunity (inferred): software that turns a spare Mac into a monitored Time Machine and file server in one step. Overlaps finding 30.
- Clone difficulty: medium.

**8. Screen Time and parental controls on the Mac are unreliable.**
- Evidence (verified): [9to5Mac "Screen Time is broken", 1 Feb 2024](https://9to5mac.com/2024/02/01/screen-time-is-broken-2/), [Michael Tsai "Screen Time Brokenness", 24 Sep 2025](https://mjtsai.com/blog/2025/09/24/screen-time-brokenness/), [BGR on the 2026 redesign causing problems](https://www.bgr.com/2283944/apple-parental-control-update-problems-for-users/) (needs every family device on the 27 releases; apps blocked after five minutes), Apple threads ([device-level control](https://discussions.apple.com/thread/256246904), [limits used up by idle apps](https://discussions-jp-prz.apple.com/thread/256101527)), [MacRumors forum](https://forums.macrumors.com/threads/screen-time-is-flawed.2463260). A survey cited by All About Cookies: 53% of parents say restrictions are too easy to get around.
- Repetition: high and multi-year.
- Today: Screen Time, plus cross-platform suites (Norton Family, Bark, FamiSafe) that are iPhone-first.
- Clone difficulty: medium-hard. Enforcement on macOS needs system-level entitlements; that is also why few indies try. Inferred: a Mac-only, local, per-Mac tool (homework Mac, shared family iMac) avoids the cross-device sync that breaks Apple's own.

**9. iCloud Drive gets stuck and there is no way to see why.**
- Evidence (verified): Eclectic Light: "there's no way for a user to tell directly what's going on in iCloud" ([Apr 2026](https://eclecticlight.co/2026/04/06/understanding-and-testing-icloud/)); [TidBITS "Unsticking iCloud Drive"](https://tidbits.com/2023/10/12/cloudy-with-a-chance-of-insanity-unsticking-icloud-drive/) and [TidBITS Talk](https://talk.tidbits.com/t/icloud-drive-vagaries/33222); Apple threads through 2026 ([never finished syncing](https://discussions-jp-prz.apple.com/thread/256219608), [stuck on "Uploading X items"](https://discussions-cn-prz.apple.com/thread/256158466), [Tahoe 26.5.2 Desktop stuck for days, July 2026](https://discussionsjapan.apple.com/thread/256324666?page=1)); [Apple developer forum](https://developer.apple.com/forums/thread/837682).
- Scripts in use (the product-gap signal): `brctl diagnose`, `brctl download`, `fileproviderctl check`, killing `bird` and `fileproviderd`, moving files out and back one at a time.
- Today: Cirrus (free, Eclectic Light) for testing and log reading. No consumer-grade "what is stuck, why, fix it" tool surfaced.
- Clone difficulty: medium. No public API for sync state; it means wrapping undocumented tools and parsing logs, which is fragile across releases. That fragility is the moat.

**10. Windows jump to the wrong display or shrink after sleep with external monitors.**
- Evidence (verified): Apple threads across Monterey to Tahoe: [Mac mini M4 dual display, 2+ pages](https://discussions-jp-prz.apple.com/thread/256159052), [windows move off external monitors](https://discussions-jp-prz.apple.com/thread/256126170), [apps resize after lock in Tahoe](https://origin-discussions2-us-dr-prz.apple.com/thread/256174389), [problems with multiple monitors in Tahoe](https://origin-discussions2-us-dr-prz.apple.com/thread/256176708), [re-home to MacBook screen after every sleep](https://discussions-kr-prz.apple.com/thread/256180494); an Adobe thread on the same thing runs 6+ pages ([link](https://community.adobe.com/t5/illustrator-discussions/window-and-panels-moving-when-mac-goes-to-sleep/m-p/13288216/page/6)). macOS 27 complaints include multi-display Mission Control glitches ([roundup](https://www.switchingtomac.com/macos-27-golden-gate-reviews-complaints-problems-fixes/)).
- Today: cable swaps and resolution tricks. Threads close without a fix.
- This is a sub-need inside the saturated window-manager category: automatic snapshot and restore keyed to display configuration, including Spaces. Inferred: a few older utilities attempt it; none was named in any thread snippet.
- Clone difficulty: easy to medium. Spaces assignment has no public API, which is the hard part.

**11. Liquid Glass.**
- Evidence (verified): [MacRumors threads, 30+ pages](https://forums.macrumors.com/threads/do-you-like-liquid-glass-on-mac.2462862/page-33), [Apple thread, Jun 2026](https://discussions.apple.com/thread/256317327), how-to coverage from Macworld, Tom's Guide, OSXDaily, ifun.
- Today: SolidGlass and Terminal flags. Users report Apple removing the flag in point releases, and glitches when it is off.
- Clone difficulty: easy, but the ground is Apple's to pull away. Avoid.

### C. Vendor retirements that strand Mac users

**12. Microsoft To Do retires 30 June 2027 (announced 19 November 2026), Mac and iOS apps included.**
- Evidence (verified): [9to5Mac](https://9to5mac.com/2026/11/19/microsoft-to-do-is-retiring-including-mac-and-ios-apps/), [Neowin: personal users left without a replacement](https://neowin.net/news/microsoft-is-killing-off-to-do-in-2027-leaving-personal-users-without-a-replacement), [Windows Central](https://www.windowscentral.com/software-apps/microsoft-to-do-survived-years-of-neglect-but-its-now-headed-to-the-microsoft-graveyard), [PCWorld](https://www.pcworld.com/article/3294529/microsoft-is-killing-to-do-heres-where-to-move-your-data.html), [Michael Tsai, 23 Nov 2026](https://mjtsai.com/blog/2026/11/23/microsoft-retires-to-do-app/). Work accounts are pointed to Planner; Microsoft says it has no plans for a native Mac Planner app. Export format not yet known.
- Today: Reminders, Todoist, TickTick, Any.do (already shipped an importer), Google Tasks.
- Opportunity: a six-month migration window. Two angles: a free importer attached to a simple list app, or a native Mac client for Planner for the work accounts Microsoft is sending to a web page.
- Clone difficulty: easy. To-do apps are crowded; the only edge is timing and the importer.

**13. Microsoft Publisher retired October 2026; .pub files have never opened on a Mac.**
- Evidence (verified): [Microsoft support](https://support.microsoft.com/en-us/publisher), [Computerworld](https://computerworld.com/article/4224008/microsoft-is-pulling-the-plug-on-publisher-what-now.html), university IT notices (WashU, Wisconsin, W&M, ODU, Memorial). Microsoft's bulk converter is a PowerShell script that needs a licensed Publisher install. No Mac-native converter surfaced.
- Inferred: LibreOffice can open many .pub files, so a small native wrapper is feasible.
- Clone difficulty: easy to medium. One-off need per user, so a low-price utility.

**14. Classic Outlook for Mac stops working with Exchange Online (EWS retired 1 October 2026).**
- Evidence (verified): [Microsoft support](https://support.microsoft.com/en-us/outlook/end-of-support-for-legacy-outlook-for-mac), [heise](https://heise.de/-10454463), [Tech Community thread](https://techcommunity.microsoft.com/discussions/outlookgeneral/legacy-outlook-for-mac-from-01-october-2026/4550685).
- Not verified: which features users lose in new Outlook. Only "show folder size" was confirmed as missing.

**15. Mail merge with per-recipient attachments cannot be done on a Mac.**
- Evidence (verified): a Microsoft Q&A thread on exactly this runs 5+ pages ([link](https://learn.microsoft.com/en-us/answers/questions/4914559/mail-merge-with-attachment-on-macbook-using-word-e?page=5)); [Tech Community thread](https://techcommunity.microsoft.com/discussions/outlookgeneral/way-to-mail-merge-to-send-attachments/4392725/replies/4504025); the standard Windows answer (Doug Robbins's Merge Tools add-in) is Windows-only for attachments; a June 2026 Q&A reports a security prompt per message. New Outlook lacks the MAPI path Word's merge uses, and classic Outlook is going away (finding 14), so this gets worse.
- Today: Power Automate flows, or mass-mailing web services.
- Opportunity: a native Mac mail-merge app that reads a spreadsheet, attaches a named file per row, and sends through the user's own account (Microsoft Graph, Gmail, SMTP).
- Clone difficulty: easy to medium. Inferred: small Mac mail-merge apps exist; none was named in the threads.

**16. Delicious Library (ended November 2024, Amazon cut the lookup feed).**
- Evidence (verified): [Michael Tsai](https://mjtsai.com/blog/2024/11/25/the-end-of-delicious-library), [Slashdot](https://tech.slashdot.org/story/24/11/27/1723213/rip-delicious-library), [MacRumors "Delicious Library 3 / Librarian Pro alternatives"](https://forums.macrumors.com/threads/delicious-library-3-librarian-pro-alternatives.2408953), [MacRumors "Movie Collector development ceased"](https://forums.macrumors.com/threads/movie-collector-development-ceased-any-alternative.2293905). Bookpedia has suspended new sales; Collectorz ended its Mac desktop app in February 2021.
- Today: iCollect Everything, LibraryThing, web services.
- Clone difficulty: medium. The app is easy; reliable item-lookup data for books, films, games and music is the hard part and the reason the incumbents died.

**17. Whisky (free Wine front end, ended April 2025).**
- Evidence (verified): [MacStories](https://www.macstories.net/linked/whisky-shuts-down-project-that-enabled-windows-gaming-on-mac/), [MacRumors](https://www.macrumors.com/2025/04/23/whisky-ends-mac-gaming-tool-crossover/), [9to5Mac "just got more expensive"](https://9to5mac.com/2025/04/23/running-windows-games-on-mac-just-got-more-expensive/).
- Today: CrossOver (paid), Mythic, and newer entrants Sevoflurane and Uncork. Being filled. Hard to build and maintain.

**18. Horos (free DICOM viewer) is failing on new macOS.**
- Evidence (verified): Horos Google Group threads ["Horos crashes with macOS Tahoe"](https://groups.google.com/g/horos-project/c/NYogZr0f1ZQ), ["Unable to run Horos on macOS Tahoe"](https://groups.google.com/g/horos-project/c/yXb4yo6secw), ["macOS 27 compatibility"](https://groups.google.com/g/horos-project/c/MOB5avWb6pg) (4.0.1 crashes the viewer on 27; lowering resolution helps).
- Today: OsiriX MD (paid, discounted to tempt Horos users), Falcon Mx and Phorlix (users complain about subscription), UnSething (a fork).
- Clone difficulty: hard. Large feature surface and "not for primary diagnosis" positioning, but the users (students, researchers, clinicians viewing their own studies) are underserved at the low end.

**19. MyHeritage Family Tree Builder dropped for Mac.** Verified: [MyHeritage help](https://www.myheritage.com/help/nb/articles/12852337-stottes-family-tree-builder-pa-mac) says it is no longer downloadable and not compatible with Sequoia. Reunion and MacFamilyTree serve the category (inferred). Low opportunity.

**20. MacUpdater (ended 1 January 2026).** Verified by several trackers. Inferred: replacements exist (Latest, others). Saturating.

**21. iMazing licence change.** Verified: MacRumors thread ["Unacceptable iMazing license policy"](https://forums.macrumors.com/threads/unacceptable-imazing-license-policy.2477208/), Trustpilot reviews about perpetual licence holders pushed to subscription. Message export, the most common use, is already served (imessage-exporter, Messages Export Pro, ChatExport, MAX Messages).

**22. Arc browser, 2Do, others (single-source, unverified).** One tracker ([theusefulmedia](https://theusefulmedia.com/apps/changes/)) says Arc stops working on 22 December 2026 and 2Do for Mac went subscription on 4 October 2026; other trackers list Notion Mail and ChatGPT Atlas as shut down. I could not confirm any of these from a second source. Check before acting.

### D. Windows-only professional tools with long-standing Mac requests

Strong evidence of demand, but none is something an indie can replace. Listed so nobody proposes them again.

**23. Power BI Desktop.** Verified: Microsoft Fabric community threads over many years ([1](https://community.fabric.microsoft.com/t5/Desktop/Download-Power-BI-on-Mac/td-p/64949), [2](https://community.fabric.microsoft.com/t5/Desktop/Will-PowerBI-Desktop-be-coming-to-Mac-I-know-it-was-answered/td-p/2204234)); still Windows-only as of June 2026 per [Parallels](https://www.parallels.com/en/apps/power-bi/). Hard.

**24. Excel Power Pivot and the Data Model.** Verified: [Microsoft support](https://support.microsoft.com/en-au/office/turn-on-power-pivot-fcafdc01-3020-4d34-a6ce-f89391799836), [Q&A March 2026](https://learn.microsoft.com/en-gb/answers/questions/5819949/power-pivot-on-macos): "no supported workaround". Hard.

**25. ArcGIS Pro.** Verified: the Esri ideas thread dates from 2011 and was closed with "no plan" ([link](https://community.esri.com/t5/arcgis-pro-ideas/arcgis-macintosh-version/idi-p/938857/page/3)); official route is Parallels ([Esri](https://doc.esri.com/en/arcgis-pro/latest/get-started/run-pro-on-a-mac.html)). Hard.

**26. Bluebeam Revu.** Mac version discontinued; Bluebeam Cloud lacks the measurement and markup depth.
- Evidence (verified): [Graphisoft community thread](https://community.graphisoft.com/t5/Collaboration-with-other/Best-PDF-editing-software-for-Mac-alternative-to-Bluebeam-Revu/td-p/222168), [Drawboard](https://www.drawboard.com/blog/does-bluebeam-work-on-mac), [machow2](https://machow2.com/bluebeam-for-mac), Setapp and several vendor comparison pages. Mostly vendor-authored, so demand is real but the size is unmeasured.
- Today: Parallels plus Windows licence, Acrobat, Drawboard, a newer app called PDFBilt.
- Clone difficulty: medium-hard. A focused native "scale, measure, count, takeoff, export quantities" PDF app is far smaller than Revu and is the one buildable item in this group.

**27. NVivo for Mac lacks Windows features.** Verified by university guides ([Lethbridge](https://library.ulethbridge.ca/NVivo/faqs), [GSU](https://research.library.gsu.edu/nvivo), [SFU comparison sheet](https://www.lib.sfu.ca/system/files/28687/nvivo14-comparison-sheet.pdf)): compound queries, framework matrices, sentiment coding and more are missing; cross-platform projects risk data loss. Sources are 2018 to 2024. Hard.

**28. Origin / OriginPro.** Verified Windows-only via aggregator pages only. Alternatives exist (Prism, Igor Pro, Veusz). Weak evidence this session.

**29. NinjaTrader, TradeStation.** Verified: a NinjaTrader forum thread asking for a Mac version has run since at least 2018 ([link](https://forum.ninjatrader.com/forum/ninjatrader-8/platform-technical-support-aa/107166-ninja-for-mac?p=1293458)); a 2026 post says it is "the only thing that's keeping me from using NT". Not buildable by a third party.

### E. Gaps that looked promising and what the search showed

**30. Running a Mac mini as a headless home server.**
- Evidence (verified but indirect): how-to coverage rather than complaints: [Tom's Hardware](https://www.tomshardware.com/desktops/mini-pcs/a-mac-mini-server-is-running-headless-in-my-closet-it-manages-my-photo-library-and-handles-my-backups), [Apple's own "Set up your Mac mini as a server" guide](https://support.apple.com/guide/mac-mini/apd05a94454f/mac) (mentions hosting local AI models for agents), 2026 guides. Recurring friction: FileVault blocks unattended boot, needs a dummy display, a pile of separate settings.
- No dedicated management app surfaced. Inferred gap: one app for unattended-boot setup, keep-alive, service supervision, health alerts and a remote status page.
- Clone difficulty: medium. Evidence of demand is inferential; validate before building.

**31. Label printing.**
- Evidence (verified): Apple threads on DYMO under Tahoe ([LabelWriter 450 Turbo not recognised, Dymo says no compatible software](https://discussions.apple.com/thread/256153219), [640CB USB fix](https://discussions.apple.com/thread/256227855), [works one day, not the next](https://discussions-kr-prz.apple.com/thread/256034789)), a [Jamf community thread](https://community.jamf.com/t5/jamf-pro/dymo-label-software-dymo-connect/m-p/258212), knock-on reports from Shopify and CellarTracker users.
- Today: vendor software, or downgrade to DYMO Label 8.7.4. The search named no third-party Mac label app.
- Clone difficulty: medium-hard. Talking to LabelWriter, Brother QL and 4x6 thermal printers natively is the moat. Ties into finding 1.

**32. File systems through FSKit (Apple API, macOS 15.4+).**
- Evidence (verified): NTFS is already crowded: TT NTFS Native (free, GPL), xntfs ($0.99), iBoysoft. ext4 is read-only: [ExtendFS](https://github.com/kthchew/ExtendFS) (GPL, also sold on the App Store). Developers report FSKit permission problems on physical disks ([Apple forum](https://developer.apple.com/forums/thread/788609)).
- Gap: ext4 read-write, and other Linux file systems. Demand evidence was not gathered (budget).
- Clone difficulty: hard. Write support risks user data.

**33. Windows install USB from an Apple silicon Mac.**
- Evidence (verified): repeated questions on [Microsoft Tech Community](https://techcommunity.microsoft.com/discussions/windowsinsiderprogram/how-do-you-burn-windows-11-iso-to-usb-on-mac/4170218/replies/4480857) (replies spanning 2024 to 2026), [Apple](https://discussions.apple.com/thread/255293119), [Dell](https://www.dell.com/community/en/conversations/optiplex-desktops/is-it-possible-to-create-windows-11-bootable-usb-on-mac/68d8fad20aa981476dc3b610), and ["Etcher for Mac not working", March 2026](https://discussions.apple.com/thread/256261059).
- Today: ISOKit, UUByte, `dd`, or a Windows VM. Easy to clone; narrow, one-off use.

**34. Kiosk or single-app lock for a Mac.**
- Evidence (verified): Apple developer forum ["Windows Kiosk mode equivalent for macOS"](https://developer.apple.com/forums/thread/707191), Apple thread ["Mac Mini Kiosk"](https://discussions-jp-prz.apple.com/thread/254709013). Answers point to MDM products (Hexnode, Workspace ONE).
- Gap: a no-MDM kiosk app for a shop, museum or reception Mac. Clone difficulty: medium.

**35. Deposition transcripts in .ptx.** Verified: proprietary encrypted format, viewer is Windows-only; a law-firm blog documented a Wine workaround in 2014 and 2015 ([link](https://nathan-chaney.squarespace.com/blog/2015/5/14/how-to-read-ptx-transcript-files-on-your-mac-yosemite-update)); Apple threads ask the same ([link](https://discussions.apple.com/thread/251586030)). Tiny market; hard (format).

**36. Health data on the Mac.** Verified: Apple's redesigned Health app shipped 14 December 2026 for iPhone and iPad only ([Apple Newsroom](https://apple.com/newsroom/2026/12/the-redesigned-apple-health-app-is-now-available)); one 9to5Mac commenter: "I just want to see my Health data on my Mac." Third-party landscape not checked (budget). Weak evidence so far.

**37. Astrophotography capture and sequencing.** Verified: N.I.N.A., SharpCap and DeepSkyStacker are Windows-only; stacking is covered on Mac (Siril, PixInsight, Astro Pixel Processor, Planet Stacker X) but no native capture/sequencing replacement surfaced; an [Apple thread](https://discussions-cn-prz.apple.com/thread/256189776) asks. Hard (camera and mount drivers).

**38. One-time-purchase personal finance.** Verified: Quicken Mac is subscription-only; forum users say nobody offers a one-time option with bank sync ([Motley Fool forum](https://discussion.fool.com/t/suggestions-for-money-management-software-not-subscrip-ion/124803)); machow2's roundup has 13+ comment pages. Structural: bank feeds cost money every month. Moneydance and Moneyspire partly serve it.

**39. DisplayCAL.** Verified: a community Python 3 port works on Apple silicon but needs a Terminal command to clear quarantine ([Blackmagic forum](https://forum.blackmagicdesign.com/viewtopic.php?p=1154816)); Spyder X reported not working on current macOS ([Adobe community](https://community.adobe.com/t5/photoshop-ecosystem-discussions/i-m-looking-for-a-good-hardware-monitor-calibration-tool/m-p/15195539)). Niche; medium-hard.

### F. Checked and closed, or already crowded (do not pursue)

- **ChessBase for Mac**: ChessBase shipped its own Mac version in November 2026 ([ChessBase](https://en.chessbase.com/post/chessbase-finally-on-mac)).
- **Subtitle Edit**: now has a macOS build; Subtitle Studio, Aegisub, Jubler, Flixlar also exist.
- **Legal redlining**: Litera has a native Mac app (online-only) ([Legaltech Hub](https://www.legaltechnologyhub.com/vendors/litera-for-mac-by-litera/)); Macro also compares on Mac.
- **Vectric on Mac**: Vectric released Spark for macOS; full VCarve still needs Parallels.
- **Android phone with a Mac**: Synqed, Bounce Connect, Nearo, AirSync, EasyJoin, KDE Connect. Crowded in 2026.
- **Native Calibre alternative**: BookShelves, Citadel, Readest, Calibread, BiblioFuse, and VoxCarrel 1.0 (December 2026). Crowding fast.
- **One-time-purchase PDF editor**: PDF Expert, Foxit, UPDF, PDNob, PDFgear. Nitro (ex-PDFpen) has moved to subscription and stopped Mac upgrades from v13, so there is a stranded base, but the replacements are plentiful.
- **iMessage export to PDF**: served (see 21).
- **Picasa-style folder photo manager**: Sortroom, digiKam, Mylio, Ente.
- **CAT tools for translators**: CafeTran, Wordfast Pro, OmegaT, Swordfish run natively; memoQ stays Windows-only.
- **Ham radio logging**: MacLoggerDX, RUMlogNG, SkookumLogger, RYRY and others.
- **Teacher gradebooks, small-business Mac admin without MDM**: searches returned nothing usable. No evidence either way.
- **Shortcuts triggers on Mac**: inferred from background knowledge that Tahoe added Mac automations; one snippet still cites Shortery as filling the gap. Unresolved.

---

## Ranked top 12 by strength of evidence

Ranking weighs number of independent sources, recency (2026), and whether users are visibly using workarounds. Buildability is noted but did not set the order.

1. **Legacy printers, scanners and label printers after Rosetta** (findings 1, 31). Broadest evidence: 57% of scanned Macs carry Intel printer drivers; vendor notices; press in three languages. Hard to build, which is the point.
2. **Garmin BaseCamp replacement** (2). Named, dated, vendor-confirmed dead end; active multi-page forum; one indie entrant with stated gaps.
3. **Screen Time and parental controls on the Mac** (8). Multi-year, multi-outlet, worsened by the 2026 redesign.
4. **iCloud Drive sync visibility and repair** (9). Users are running undocumented Terminal commands; authoritative writers say no tool exists.
5. **Microsoft To Do retirement** (12). Dated deadline, personal users told there is no replacement, no native Mac Planner.
6. **Window layout lost after sleep with external displays** (10). Many threads over five macOS versions, none resolved.
7. **Mail merge with attachments on Mac** (15). Five-page Microsoft thread, Windows-only standard answer, getting worse as classic Outlook goes.
8. **Launchpad removal** (6). Loudest complaint of all, but already saturated. Listed for honesty, not as a recommendation.
9. **Bluebeam-class construction PDF measurement and takeoff** (26). Steady demand; evidence is mostly vendor pages.
10. **Horos failing on macOS 26 and 27** (18). Clear project-forum evidence; alternatives are paid or subscription.
11. **Delicious Library and the collapse of Mac cataloguing apps** (16). Three products gone or frozen; lookup data is the obstacle.
12. **Orphaned file formats on Mac: Publisher .pub, Finale .musx, deposition .ptx** (13, 5, 35). Each is small; together they are a "rescue my old files" line.

Strong evidence but not addressable by an indie: Power BI Desktop, Excel Power Pivot, ArcGIS Pro, NVivo parity, NinjaTrader (23 to 25, 27, 29).

## Stranded user bases (app, what happened, when)

| App | What happened | When | Evidence of base | Replacement state |
|---|---|---|---|---|
| Garmin BaseCamp (Mac) | Intel-only, Garmin says no Apple silicon plan; Garmin Express fails to install on macOS 27 | Dies with macOS 28, autumn 2027 | Dedicated Garmin forum, multi-page thread | One indie (Trailshelf), partial |
| Intel-only printer/scanner/label drivers | Rosetta not preinstalled in 27, gone in 28 | Sep 2026 / autumn 2027 | 57% of Macs in Rosetta Check data | AirPrint where supported; otherwise none |
| Intel-only AU/VST2 plug-ins | Same | Autumn 2027 | Trade press, vendor advisories | None possible |
| SketchUp Make 2017 | Intel-only, no longer officially downloadable | Autumn 2027 | Repeated SketchUp forum threads | Web version, paid tiers |
| Finale | Discontinued; support ended; last supported macOS 14 | Aug 2024 / Aug 2025 | 35-year product | Dorico, MuseScore |
| Microsoft To Do (Mac, iOS) | Retiring; no replacement for personal accounts | 30 Jun 2027 | Major press coverage | Any.do importer, Todoist, Reminders |
| Microsoft Publisher files | Product retired; never on Mac | Oct 2026 | University IT notices | No Mac converter found |
| Classic Outlook for Mac | Stops working with Exchange Online | 1 Oct 2026 | Microsoft notice | New Outlook |
| AirPort Time Capsule backups | AFP removed | macOS 27 (some reports say 26) | 5+ page Apple thread | SMB NAS, old Mac |
| Launchpad | Removed | macOS 26, Sep 2025 | 5 to 10 page Apple threads | Many clones |
| Delicious Library | Amazon feed cut, app withdrawn | Nov 2024 | Long-standing Mac classic | Weak (Bookpedia sales suspended, Collectorz Mac ended 2021) |
| Whisky | Development ended | Apr 2025 | Wide press coverage | CrossOver, Mythic, Sevoflurane, Uncork |
| Horos | Volunteer project; crashes on Tahoe and 27 | 2025 to 2026 | Project forum threads | OsiriX MD (paid), Falcon (subscription), forks |
| MacUpdater | Discontinued | 1 Jan 2026 | Trackers | Latest and others |
| PDFpen / Nitro PDF Pro | Acquired; subscription; no upgrades from v13 | 2021 onward | Support threads | Many |
| iMazing | Perpetual holders pushed to subscription | 2024 onward | MacRumors thread, Trustpilot | Partial |
| MyHeritage Family Tree Builder (Mac) | Withdrawn | By macOS 15 | Vendor help page | Reunion, MacFamilyTree |
| Bluebeam Revu (Mac) | Mac version discontinued | 2020 (from background knowledge, not verified this session) | Vendor comparison pages | Parallels, Drawboard, PDFBilt |
| Arc, 2Do | Shutdown 22 Dec 2026 / subscription 4 Oct 2026 | **Single unverified tracker** | n/a | n/a |

## Not searched (budget ran out)

Health-on-Mac third-party apps; Chromecast/DLNA casting from Mac; invoicing for freelancers; font managers (Suitcase, FontExplorer); Scrivener and Paprika stagnation; Aperture and Apple Photos power tools; Blue Iris-style camera recording; DTF/RIP print software; medical dictation; Power Users forum automation threads; Product Hunt comments; Setapp reviews; X, Mastodon and Bluesky threads; direct Reddit and Hacker News reading (blocked).

To do this properly the session needs reddit.com, news.ycombinator.com or hn.algolia.com, mjtsai.com, forums.macrumors.com and discussions.apple.com allowed for fetching.
