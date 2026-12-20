# PDF accessibility tool and Publisher converter: deep check

*20 December 2026. Checks ideas 1 and 2 from `New app ideas.md`.*

## Verdict

- **PDF accessibility checker and fixer: don't build it as a standalone product.** The ideas report said no Mac app existed. That was wrong. A free Mac checker exists, a paid Mac fixer launched this month at $89, and the maker of the Windows standard has said Mac versions are in development.
- **Publisher converter: not a product, but a reasonable tool to add to FileCaddy.** Mac converters already exist at $10–50, plus free routes. Inside FileCaddy's $14.99 pack it would be the cheapest offline option and gives you one more landing page.

Both corrections come from searching the App Store and the web by product type, which the first pass did not do.

## What I got wrong in the ideas report

| Claim in the ideas report | What the check found |
|---|---|
| PDF accessibility: 0 existing Mac apps | At least two native Mac tools, two large editors with the feature, and a Mac version of the standard tool in development |
| Publisher converter: 0 existing Mac apps | Five Mac App Store apps, at least two more sold direct, and free routes |
| "The fixing can't be copied quickly" | A new entrant already ships automatic tagging and fixing |

The directory list I built does not cover the Mac App Store, and these tools happen to live there or on their own sites.

## PDF accessibility: who is already there

| Tool | Platform | Price | What it does |
|---|---|---|---|
| PDFix Desktop Lite | Mac, Windows | Free | Checks against both PDF/UA versions and WCAG, using the open-source veraPDF engine |
| Lekt | Mac (Apple silicon), Windows | Checker free; $89 once; $199 a year for teams and batches | Offline checker, reading-order preview, automatic tagging and fixing. Listed on Product Hunt as launched this week |
| PAC and axesPDF (axes4) | Windows today | PAC is free | The standard checker. In a January 2026 Q&A, axes4 said a Mac version of PAC was in development with a prototype due in March, and a Mac version of axesPDF was scheduled for the second half of 2026. I found no confirmation either has shipped |
| Adobe Acrobat Pro | Mac, Windows | $19.99 a month | Full check and tag editing |
| Foxit PDF Editor | Mac | Paid | Accessibility check and tag editing |
| PDF Accessibility Checker (App Store) | iPhone, iPad | Free | Plain-language check, released October 2026 |
| University-built tools | Web | Free to their staff | Penn State, Ohio State and the Cal State system each run an automated remediation tool for their own documents |

What this means:

- **The checker is free twice over.** PDFix and Lekt's free tier both do it, with the same open-source engine I proposed using.
- **The fixer has a direct rival** at a one-time price below what I estimated institutions would pay per year.
- **The standard-setter is coming.** If PAC ships on Mac, the "PAC is Windows-only" gap, which was the whole pitch, closes.
- **The biggest buyers are building their own.** Several universities already give staff an in-house tool.
- **The deadline moved once already.** The US rule's dates were extended by a year in April 2026.

**What is left:** a simple "check a PDF for accessibility problems" tool inside FileCaddy, with fixes for the easy items (document title, language, missing alternative text). That would be a small feature for existing users, not a reason for anyone to buy.

## Publisher converter: who is already there

| Tool | Where | Price | Last updated |
|---|---|---|---|
| PUB Converter for MS Publisher (RootRise) | Mac App Store | $39.99 | January 2026 |
| PUB Reader for MS Publisher (RootRise) | Mac App Store | $29.99 | January 2026 |
| PUB Editor & Converter (Pocket Bits) | Mac App Store | $49.99 | March 2017 |
| PUB Viewer & Converter (Pocket Bits) | Mac App Store | $29.99 | March 2017 |
| PUB to PDF: PUB File Viewer | Mac App Store | $9.99 | Released 3 December 2026 |
| PubKeep | Direct, with a web converter | Three files free | – |
| PubHarbor | Direct | – | – |
| LibreOffice | Direct | Free | Current; fidelity varies |
| Web converters (several) | Browser | Free | Files are uploaded |

What this means:

- **A standalone app would be the eighth option**, and one new entrant already undercut the old ones at $9.99 this month.
- **The old apps look weak.** Two have not been updated since 2017, and the App Store search showed no ratings for any of the Mac ones.
- **FileCaddy has a real angle:** $14.99 for the whole pack against $30–50 for a single-purpose app, with no upload. Free LibreOffice is the main alternative, and it is a large install with uneven results.

**Recommendation:** add "Convert Publisher files" to FileCaddy with its own landing page. Treat it as one more tool and one more search phrase, not as a launch. The build cost is the thing to check first: macOS cannot read the format, so the tool must bundle a reader. LibreOffice's Publisher import library is open source; its licence terms and output quality need testing on real files before committing.

## What this changes

1. **Ideas 1 and 2 come off the new-product list.** One becomes a FileCaddy tool; the other is dropped.
2. **Every remaining idea needs an App Store search before anything else.** That includes the Garmin BaseCamp successor and the handwriting app. My "no rivals found" statements are not reliable until that is done.
3. **Your working asset is FileCaddy's model:** many small tools, one page per search phrase, one low price. The research is more useful as a source of tools to add than as a source of new apps. Candidates from the notes that FileCaddy does not have: Publisher conversion, a basic PDF accessibility check, creating and validating German e-invoice files from a PDF, and mail merge with a different attachment per recipient.
4. **Idea 4 still stands:** Siri AI, Spotlight actions and Mac Live Activities in FileCaddy. It does not depend on finding an empty niche.

## Limits

- **App Store results come from Apple's search interface**, which returns at most about 30 apps per query and no rating counts for Mac apps. There may be more rivals than listed.
- **Lekt's details are from its own Product Hunt posts.** I found no independent review, and I have not tested any of these tools.
- **The axes4 Mac plans are from a January 2026 Q&A.** Whether they shipped is unknown.
- **I could not read forums directly**, so I still have no measure of how many people are looking for either tool.

## Sources

- Apple App Store search results (Mac and iOS) for Publisher and PDF accessibility terms, 20 December 2026
- filecaddy.app page list and tool pages
- [PDFix Desktop Lite](https://pdfix.net/products/pdfix-desktop-lite/)
- [Lekt](https://lektpdf.com/) and its [Product Hunt listing](https://www.producthunt.com/products/lekt)
- [axes4 Q&A on PAC 2026 and Mac plans](https://support.axes4.com/hc/en-us/community/posts/32684294585746-Q-A-for-the-Ask-the-Expert-Session-on-13-01-26-How-Artificial-Intelligence-in-PAC-2026-Simplifies-Manual-Accessibility-Checking)
- [Free PDF accessibility checkers compared](https://thelatexlab.com/blog/free-pdf-accessibility-checkers-compared/)
- [Penn State PDF remediation tool](https://www.psu.edu/news/university-libraries/story/university-libraries-launches-new-self-serve-pdf-remediation-tool), [Ohio State](https://it.osu.edu/pdf-remediation-tool), [Cal State LA](https://www.calstatela.edu/accessibility/pdf-accessibility-remediation)
- [Office Watch: opening .pub files after Publisher's end](https://office-watch.com/2026/open-pub-files/)
- [Computerworld on Publisher's retirement](https://computerworld.com/article/4224008/microsoft-is-pulling-the-plug-on-publisher-what-now.html)
- [Apple Community thread on converting .pub with LibreOffice](https://discussions.apple.com/thread/7509590)
