# New app ideas: where the openings are

*20 December 2026. Built on four research tracks (Apple's 2025–2026 platform changes, unmet Mac demand, iPhone and iPad, and hard-to-clone niches) plus the 15,761-app directory list. Full notes are in `research_notes/New app ideas/`.*

## The short version

The last three deep checks failed the same way: a visible consumer utility with revenue attracts dozens of clones and a free version within a year. So I changed the test. An idea passes only if it has at least two of these:

1. **A date that forces people to act** (a law, a retirement, an operating system cut-off).
2. **Something that takes upkeep or domain knowledge to do well**, so a weekend clone falls short.
3. **A buyer who is a professional or an institution**, not someone browsing for a nicer menu bar.
4. **A new Apple capability almost nobody has used yet**, where being early earns Apple's attention.

Seven ideas pass. My pick to start with is the **PDF accessibility checker and fixer**, with the **Publisher file converter** as a small, fast first release alongside it.

## The shortlist

| # | Idea | Platform | Forcing date | Existing Mac apps found | Clone risk | Fit for you |
|---|---|---|---|---|---|---|
| 1 | PDF accessibility checker and fixer | Mac | US deadlines April 2027 and April 2028; EU law already in force | 0 in the directory list | Checker: medium. Fixer: low | Strong: file handling |
| 2 | Publisher (.pub) file converter | Mac | Publisher retired October 2026 | 0 | Medium | Strong: small, quick |
| 3 | Garmin BaseCamp successor | Mac | BaseCamp stops opening with macOS 28, autumn 2027 | 1 partial rival | Low | Medium: bigger build |
| 4 | Siri AI, Spotlight and Live Activity support in your current apps | Mac, iPhone | Siri AI opens to App Store apps in spring 2027 | – | – | Strong: cheap |
| 5 | Handwriting-to-structure app for iPad | iPad | New public API in iPadOS 27 | No adopters found | Medium | New platform for you |
| 6 | German e-invoice converter and inbox | Mac | 1 January 2027 and 1 January 2028 | 0 in the list; App Store rivals appearing | Medium | Needs German rules knowledge |
| 7 | App Store asset studio (iPhone capture, Mac finishing) | Mac + iPhone | Reported April 2027 deadline for iPhone Duo screenshots | 2 | Medium | You need this tool yourself |

### 1. PDF accessibility checker and fixer for Mac

- **The need:** organisations must publish PDFs that screen readers can use. The standard free checker, PAC, runs only on Windows. Mac users are sent to a web tool, a command-line validator, or Acrobat Pro at $19.99 a month.
- **Who pays:** universities, local government, agencies and designers who produce documents. Several US university pages tell staff to use PAC and note the Mac gap.
- **The date:** the US rule for public bodies takes effect on 26 April 2027 for larger ones and 26 April 2028 for smaller ones. The European Accessibility Act is already in force.
- **Why it resists clones:** an open-source validator (veraPDF) can power the checking, so a checker alone can be copied. The fixing cannot be copied quickly: reading order, table headers, alternative text and the tag structure. Buyers also need results that hold up in an audit.
- **First version, 6–8 weeks:** drop in PDFs, get pass or fail per rule in plain language, preview the reading order, export a batch report for a folder, and fix the simple things (title, language, tab order, alternative text).
- **Price guess:** $99–249 a year per seat, sold in multiples to institutions. This is an estimate, not a measured figure.
- **Check first:** veraPDF's licence terms for bundling, and whether PDFix already has a good Mac build.

### 2. Publisher file converter

- **The need:** Microsoft retired Publisher in October 2026. Its files have never opened on a Mac, and Microsoft's own bulk converter needs a licensed Windows copy of Publisher.
- **Evidence:** Microsoft's notice and IT notices from at least five universities. No Mac converter turned up in search or in the directory list.
- **Build:** LibreOffice can already read many of these files, so a native app that converts a folder to PDF or an editable format is a small project.
- **Limits:** each person needs it once, so it is a $15–30 utility with site licences for schools and offices, not a lasting business. Its value to you is speed and a first step into "rescue my old files", which could extend to other dead formats.

### 3. Garmin BaseCamp successor

- **The need:** BaseCamp is Garmin's desktop route planner. It is Intel-only, Garmin has said there is no plan for an Apple silicon version, and Intel apps stop opening in macOS 28 next autumn. The Garmin forum thread is titled "The end is nigh for BaseCamp Mac users".
- **Rival:** one indie app, Trailshelf (free, Pro $29), which by its own account cannot yet read Garmin's maps or connect to several device families.
- **Why it resists clones:** Garmin's map formats and device transfer quirks. That is also why it is the largest build on this list.
- **My view:** the strongest single stranded user base found, but only worth it if you want a product with hardware testing and a long tail of device support.

### 4. Get your current apps ready for what Apple just opened

This is not a new product. It is the cheapest item here and has a clear window.

- **Siri AI app skills:** in developer preview since iOS and macOS 27.3 (14 December). App Store submissions open in spring 2027. Apple's 2026 Apps of the Year were both cited for Siri integration.
- **Live Activities on Mac:** arrived in macOS 27.3 a week ago. They suit any long-running job, such as a batch file operation showing progress in the menu bar and on the iPhone.
- **Spotlight actions:** available since macOS 26 and still lightly used. Your app's actions become available from the system launcher.

### 5. Handwriting-to-structure on iPad

- **What changed:** handwriting recognition became a public API in iPadOS 27, on device, in 29 languages. Apple called it one of its most requested capabilities. The research found no third-party apps using it yet.
- **Idea shapes:** handwritten field logs and forms that become tables, marking of children's maths worksheets, script practice.
- **Caveat:** this is the best timing with the least demand evidence. It needs one specific audience chosen before any building.

### 6. German e-invoice converter and inbox

- **The date:** German businesses above €800,000 turnover must issue structured e-invoices from 1 January 2027, and all businesses from 1 January 2028.
- **Narrow angle:** turn any PDF invoice into a valid file, and validate and archive incoming ones. Full invoicing apps are already competing; this piece is less covered.
- **Caveat:** supply is filling, and the rules need ongoing attention. Only sensible if you are willing to support the German market properly.

### 7. App Store asset studio

- **Why now:** screen recording on iPhone got a much simpler API in iOS 27. Apple's foldable iPhone reportedly makes its screenshot size mandatory from April 2027, which I could not confirm in Apple's documentation.
- **Link to earlier work:** the one growing product in the screen recorder check was a mockup and demo tool, at about $1,700 a month.
- **Caveat:** the ceiling looks low, and this sits closest to the crowded recorder niche.

## Looked good, then dropped

| Idea | Why dropped |
|---|---|
| Launchpad replacement | The loudest complaint found, and already saturated. |
| Microsoft To Do replacement (retires 30 June 2027) | To-do apps are crowded; a rival already ships an importer. |
| Alarm apps on Apple's new alarm API | One solo app reported about $50,000 in 28 days, and the niche filled within a year. |
| Parental controls on Mac | Real, long-running complaint, but needs system permissions that are hard to get. |
| iCloud sync repair tool | Real need, but depends on undocumented commands that change between releases. |
| Printer and scanner drivers after the Intel cut-off | The largest stranded group, but it means writing device drivers. |
| Font manager | Old leaders are weak (one rated 2.8 at $120), but good modern apps already exist. |
| AI chat, calorie, habit and meeting-note apps on iPhone | Absorbed by the system or dominated by funded companies. |

## What Apple's changes mean for the apps you already have

- **New permission prompts.** macOS 27.3 split the control permissions and made disk access per folder. Utilities that touch files or other apps need their first-run flow reworked.
- **Intel is over.** macOS 27 and its developer tools are Apple silicon only.
- **Apple's server AI model is free** for small developers under two million downloads, and now accepts images. Features that needed a paid API a year ago may now cost nothing to run.

## How solid this is

- **Most demand evidence is from search result summaries.** The network blocked Reddit, Hacker News, MacRumors and most Apple news sites, so the researchers could not open threads or count votes. Apple's own pages were readable and are the firmest part.
- **Two tracks ran out of search budget** before finishing. Seven leads in the notes were never checked.
- **I have not independently verified the 2026 platform facts** the researchers reported, such as the foldable iPhone details and the exact Siri AI timetable.
- **"No existing apps" means none in my directory list or in search results.** The Mac App Store itself was not searched systematically.
- **Prices and market sizes are estimates.**

## Suggested next step

Run the same deep check on ideas 1 and 2 that the Dock, download manager and screen recorder got. For that I would ask you to approve access to the forum sites that were blocked, so the demand evidence can be read directly instead of through summaries.
