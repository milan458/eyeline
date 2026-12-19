# Direct competitors: macOS notch / under-camera overlay teleprompters (as of 19 Dec 2026)

**Read this first: how the evidence was gathered**

- This session's network allowed only `github.com` and `apps.apple.com` page fetches plus web search. Product Hunt, Setapp, Reddit, Hacker News, heise, TrustedReviews and every vendor site (notchie.app, notchprompter.com, cuenotch.com, moody.mjarosz.com, tellieapp.com, etc.) could **not** be opened. Facts from those are marked **[snippet]**: they come from search-result summaries, not from reading the page.
- Facts marked **[fetched]** were read from the page itself on 19 Dec 2026.
- Mac App Store pages show day and month but no year. The years below (2026) are inferred from app IDs, "© 2026" notices and context; treat them as likely, not certain.
- No Mac App Store listing in this niche showed a star rating: every one I opened said it "hasn't received enough ratings or reviews to display an overview" (US store). That is itself a traction signal.

---

## 1. Which products exist? (inventory)

### Takeaway
At least 20 commercial or free-store apps and 15+ open-source repos put a teleprompter in or under the Mac notch. Almost all appeared in the 12 months since late December 2025, and the feature set in the Eyeline plan (voice-follow, notch morph, slide notes, hide from capture) is already offered, in parts or in full, by several of them, including free ones.

### Cited Findings

**A. Dedicated notch teleprompters, commercial or store-distributed**

| # | Product | Developer | First release | Price / model | Channel | Min macOS |
|---|---|---|---|---|---|---|
| 1 | Notchie | Adam Mortka (solo) | 31 Dec 2025 | $29.99 one-time; also on Setapp | MAS, direct site, Setapp | 14.6 |
| 2 | Moody | Michał Jarosz | PH launch 30 Jan 2026 | $39 one-time (one outlet said $59); free trial | Direct (Payhip) | 14.7 or 15 (sources differ) |
| 3 | NotchPrompter | Jakub Pomykała | not confirmed (early 2026) | Free from GitHub; $4.99 on MAS | GitHub + MAS | 14.6 |
| 4 | CueNotch | Siddharth Radhakrishnan | ~Mar 2026 | Free tier; Pro $7.99/week or $29.99 lifetime | MAS | 14.0 |
| 5 | Mootch | François Pérez | 16 Mar 2026 | Free, no IAP | MAS | 14.0 |
| 6 | Aira | Sankirth Kalahasti | 9 May 2026 | Free, no IAP | MAS | 14.4 |
| 7 | GlassCue (floating, not notch-shaped) | Wesley Matlock / INSOC | 24 Apr 2026 | $9.99 one-time | MAS | 15.0 |
| 8 | Notch Prompter | Nikita Pishchugin | 7 Apr 2026 | $3.99 one-time | MAS | 13 |
| 9 | EyeLine: Notch Teleprompter | James R.C. Smith | 2026 | $0.99 one-time | MAS | 15.6 |
| 10 | Tellie | skytech (tellieapp.com) | 2026, date not found | Free basic + Pro (price not found) | not confirmed | not found |
| 11 | Avocado (avocadonotch.com) | not found | 2026 | Free + Pro $7.99/mo or $79.99/yr | not confirmed | not found |
| 12 | ShareSpeak | not found | 2026 | $14.99 one-time | not confirmed | not found |
| 13 | Notch (notchscript.com / trynotch.net) | not found | 2026 | $29.99 one-time, or $14.99 for 2 devices (sources conflict; may be two products) | direct; Mac + Windows | not found |
| 14 | NotchPrompt | Ali Arain (aliarain) | repo 1 Jan 2026; PH 20 Feb 2026 | "Beta Tester" tier, price not shown; repo is open source | direct + GitHub | 13 |
| 15 | Notchy | PrimoDev (lucianodiisouza) | repo 7 Feb 2026 | Free, MIT | direct/GitHub | not found |
| 16 | Teleprompter Island | insidethebox | Mac build 22 Sep 2026 | Paid, Mac + iOS (price not found) | not confirmed | not found |
| 17 | Textream (see OSS) | Fatih Kadir Akın | repo 8 Feb 2026 | Free, MIT | GitHub DMG, Homebrew, MAS + iOS App Store | 15.0 |
| 18 | NotchPrompter (different app, same name) | magnram | repo 23 Sep 2026 | Free, MIT; paid Pro tiers only on the planned iPhone app | MAS + GitHub DMG | 15.0 |

Sources for the table:
- Notchie: developer Adam Mortka, $29.99, macOS 14.6+, version 1.0 dated 12/31/2025, English only, 1.7 MB **[fetched]** — [Mac App Store](https://apps.apple.com/us/app/notchie/id6756745307?mt=12). Setapp listing exists **[snippet]** — [Setapp](https://setapp.com/apps/notchie). Site title reads "Notchie 4.0" **[snippet]** — [notchie.app](https://www.notchie.app/).
- Moody: PH launch 30 Jan 2026; $39 on Payhip; support address at mjarosz.com; free iPhone "Moody Remote Control" companion **[snippet]** — [Product Hunt](https://www.producthunt.com/products/moody-notch-prompter/launches), [Payhip](https://payhip.com/b/7Sgfc), [moody.mjarosz.com](https://moody.mjarosz.com/). A TrustedReviews article (reposted on NewsBreak) gives $59 with a free trial and macOS 14.7+; Moody's own site says macOS 15+ **[snippet]** — [TrustedReviews](https://www.trustedreviews.com/news/this-app-turns-your-macbooks-notch-into-something-very-useful).
- NotchPrompter (Pomykała): 728 stars, 46 forks, 9 open issues, 152 commits, README carries a Mac App Store badge and links notchprompter.com **[fetched]** — [GitHub](https://github.com/jpomykala/NotchPrompter). $4.99 on MAS or free from GitHub; macOS 14.6+ **[snippet]** — [ShareSpeak comparison](https://sharespeak.co/best-teleprompter-mac), [MAS](https://apps.apple.com/us/app/notchprompter/id6760967658?mt=12). One aggregator lists $9.99 instead **[snippet]** — [PayOnceApps](https://payonceapps.com/application/notchprompter).
- CueNotch: prices, free-tier limit (3 starts a day, scripts up to 100 words), 3-day Pro trial, v4.3.6 dated 4 Nov, 10 UI languages, 46.3 MB **[fetched]** — [Mac App Store](https://apps.apple.com/app/cuenotch/id6760926058). Launch month March 2026 **[snippet]** — [apps.deals blog](https://blog.apps.deals/best-teleprompter-apps-mac).
- Mootch: free, v1.0 on 16 Mar, v2.3.1 "2d ago" (≈17 Dec 2026), 15 releases in 9 months **[fetched]** — [Mac App Store](https://apps.apple.com/app/mootch/id6759556214).
- Aira: free, v1.0.0 on 9 May, v1.1.4 on 26 May, no update since, 137.6 MB **[fetched]** — [Mac App Store](https://apps.apple.com/app/id6762571829).
- GlassCue: $9.99, v1.0 24 Apr, v2.0 17 Oct **[fetched]** — [Mac App Store](https://apps.apple.com/us/app/glasscue/id6762025186?mt=12).
- Notch Prompter (Pishchugin): $3.99, v1.0 7 Apr, v1.0.5 27 Aug, macOS 13+, 2.3 MB **[fetched]** — [Mac App Store](https://apps.apple.com/us/app/notch-prompter/id6760776568?mt=12).
- EyeLine (Smith): $0.99, macOS 15.6+, 2.8 MB, © 2026 **[fetched]** — [Mac App Store](https://apps.apple.com/us/app/eyeline-notch-teleprompter/id6759300751?mt=12).
- Tellie, Avocado, ShareSpeak, Notch: existence, prices **[snippet]** — [Tellie](https://tellieapp.com/pro), [Avocado](https://avocadonotch.com/blog/notch-teleprompter-macbook), [ShareSpeak](https://sharespeak.co/best-teleprompter-mac), [notchscript.com](https://www.notchscript.com/), [trynotch.net](https://trynotch.net/compare/notch-teleprompter-apps).
- NotchPrompt (Arain): repo created 1 Jan 2026, 23 stars, last push 8 May 2026 **[fetched via GitHub search API]** — [GitHub](https://github.com/aliarain/notchprompt/releases); site with "Beta Tester" pricing tier and macOS 13+ **[snippet]** — [notch.aliarain.com](https://notch.aliarain.com/), [notchprompt.vercel.app](https://notchprompt.vercel.app/).
- Notchy: free, MIT; 31 stars; repo created 7 Feb 2026 **[snippet + GitHub search API]** — [PrimoDev](https://apps.oprimo.dev/en/notchy/).
- Teleprompter Island: paid Mac + iOS app, Mac build 22 Sep 2026 **[snippet]** — [insidethebox](https://www.insidethebox.dev/work/teleprompter-island).
- NotchPrompter (magnram): 41 stars, MIT, macOS 15+, "A free teleprompter for the Mac", 22 commits **[fetched]** — [GitHub](https://github.com/magnram/notchprompter).

**B. Open-source notch teleprompters on GitHub** (stars as of 19 Dec 2026, from the GitHub search API)

| Repo | Stars | Created | Last push | Notes |
|---|---|---|---|---|
| f/textream | 4,563 | 8 Feb 2026 | 30 Nov 2026 | Category leader; 344 forks, 47 open issues, 45 open PRs, MIT |
| saif0200/notchprompt | 1,405 | 16 Feb 2026 | 25 Mar 2026 | Constant-speed only, no voice; unsigned; dormant since March |
| jpomykala/NotchPrompter | 728 | not confirmed | not confirmed | Also sold on MAS at $4.99 |
| akalikbergenov/cyclop | 400 | 4 Aug 2026 | 28 Oct 2026 | Multi-purpose notch panel with a teleprompter tab |
| ArunNGun/openTeleprompt | 81 | 13 Mar 2026 | 23 Nov 2026 | "Voice-activated teleprompter that lives in your Mac's notch" |
| magnram/notchprompter | 41 | 23 Sep 2026 | 8 Dec 2026 | Voice-follow, on MAS |
| LMGXENON/Snotch | 32 | 15 Mar 2026 | 15 Sep 2026 | |
| lucianodiisouza/notchy-desktop-macos | 31 | 7 Feb 2026 | 10 Nov 2026 | Notchy |
| aliarain/notchprompt | 23 | 1 Jan 2026 | 8 May 2026 | NotchPrompt |
| binghe1980/cueflow | 21 | 21 Jun 2026 | 10 Sep 2026 | |
| SnapPlug/snap-teleprompter | 17 | 24 Jun 2026 | 27 Jun 2026 | |
| glanceformac/glance | 17 | 17 Oct 2026 | 1 Nov 2026 | |
| maximfakel/capa-the-notch | 16 | 23 Sep 2026 | 8 Dec 2026 | Notch utility with teleprompter (capathenotch.tech) |
| HudsonNicoletti/Textream | 14 | 4 Jul 2026 | 23 Jul 2026 | Same name as f/textream, different project |
| saeedseyfi/tele | not read | not read | not read | MIT |

- The GitHub repository search for "notch teleprompter" returned 613 hits; that count includes awesome-lists and unrelated notch apps, so it overstates the number of real teleprompters — GitHub search API, queried 19 Dec 2026 ([f/textream](https://github.com/f/textream), [saif0200/notchprompt](https://github.com/saif0200/notchprompt), [akalikbergenov/cyclop](https://github.com/akalikbergenov/cyclop)).
- Textream page figures: 4.6k stars, 344 forks, 47 open issues, 45 open pull requests, 204 commits, MIT, author Fatih Kadir Akın, idea credited to Semih Kışlar **[fetched]** — [GitHub](https://github.com/f/textream).

**C. Adjacent: notch utilities and floating overlays with a teleprompter mode**

- notchman: general notch utility (notes, clipboard, timers, teleprompter) **[snippet]** — [notchman.com](https://notchman.com/).
- Lucid Notes: notes app with a "Notch Teleprompter" mode; it also publishes a "7 compared" guide to the category **[snippet]** — [App Store](https://apps.apple.com/ca/app/lucid-notes/id6757122476), [lucidnotes.app](https://lucidnotes.app/guides/best-notch-teleprompter-apps-mac/).
- VoicePrompter (on Setapp), PrompterX (Product Hunt), CueVoice, "Floating Teleprompter: Record", "Teleprompter-Floating Notes", StickyPresenter (free menu-bar app that floats notes over fullscreen Keynote) all surfaced in searches **[snippet]** — [Setapp VoicePrompter](https://setapp.com/apps/voiceprompter), [PrompterX](https://www.producthunt.com/products/prompterx), [CueVoice](https://apps.apple.com/app/id6758606333), [Floating Teleprompter](https://apps.apple.com/app/id6762077013).
- Leads from the brief that I could not match to a notch product: "Teleprompter Premium+", "Loopdeck/Cue", "AutoPrompter", Speakflow overlays. Virtual Teleprompter Lite exists on the MAS but is a classic window prompter, not a notch app **[snippet]** — [MAS](https://apps.apple.com/us/app/virtual-teleprompter-lite/id1598483936?mt=12).

### Inferences
- A single developer with an AI coding tool can ship this product in days: several repos have 4–36 commits and still deliver a working notch prompter. The barrier to entry is close to zero, which explains the count.
- At least eight vendors (CueNotch, Lucid Notes, trynotch, Tellie, Avocado, Capa, ShareSpeak, Notchy) publish their own "best notch teleprompter apps 2026" comparison pages. SEO for the category term is already a knife fight between vendors, and a newcomer's page will be one of ten.

### Gaps
- Could not open Product Hunt, Setapp or vendor sites, so launch dates for Tellie, Avocado, ShareSpeak and Notch, and the developer names behind them, are unknown.
- Creation date of jpomykala/NotchPrompter was not readable (the GitHub API refused per-repo calls); it may predate Notchie.
- I did not check Gumroad or the non-US App Stores.

---

## 2. Per-product profile: voice-follow, slides, capture hiding, trial, UX

### Takeaway
Every Eyeline v1.0 headline feature already ships somewhere: word-level voice-follow (Textream, Tellie, CueNotch, Mootch, Aira, magnram's NotchPrompter), live Keynote notes in the notch (Tellie Pro), PowerPoint notes import (Textream, CueNotch, Mootch, Avocado, NotchPrompt), and "hidden from screen sharing" (claimed by nearly all). The one thing nobody was found to offer is live current-slide sync for PowerPoint.

### Cited Findings

| Product | Voice-follow | Slides | Capture-hiding claim | Trial / free |
|---|---|---|---|---|
| Textream | Word tracking + voice-activated + classic. Apple speech; may send audio to Apple depending on Mac and language. v1.8.0 adds on-device custom speech models | Imports .pptx presenter notes; Keynote and Google Slides must be exported to .pptx first. No live sync | "Hides the overlay from screen recordings and video calls", no caveat stated | Free |
| Notchie | "Scrolls when you speak, pauses when you pause" (pace-based) | Not mentioned | "Excluded from screen sharing in supported apps" (hedged) | MAS: none. Other listings: 30-minute trial, or demo capped at 5-minute sessions |
| Moody | "Follows your voice" (vendor); a rival says it is pace-based | Not found | "Completely discreet during screen sharing and even in screenshots" | Free trial |
| NotchPrompter (Pomykała) | "Voice activation": starts and stops with speech; rivals say it cannot re-find your place after a skip | Site has a presentations page; details not read | "Not visible on screen recording apps"; site says invisible to Zoom, Google Meet "and all other screen sharing tools" | Free from GitHub |
| CueNotch | Follows speaking pace, stops on pause; "handles stumbles better" in 4.3.6 | Imports PowerPoint, per-slide notes, changes slides without stealing focus; Shortcuts can drive Keynote or PowerPoint | "Ghost Mode" hides from "all screen captures"; Pro-only | Free tier (3 starts/day, 100 words); 3-day Pro trial |
| Mootch | "Smart Follow", on-device Whisper, 11 languages or auto-detect, works offline | Imports .pptx notes and .key | Hidden in Zoom, Google Meet, Microsoft Teams and OBS | Free |
| Aira | "Voice-Sync", on-device, WhisperKit | None | "Overlay privacy toggle" | Free |
| GlassCue | "Follow Voice", on-device, audio "never leaves your Mac" | Clicker support (Page Up/Down), no slide app named | "Hidden from Screen Capture" toggle | None; $9.99 |
| Notch Prompter (Pishchugin) | None | None | "Completely invisible to your audience" | None; $3.99 |
| NotchPrompter (magnram) | Follows voice, words fade once said; on-device with Dictation on, Apple servers optional | None | Hidden from sharing, screenshots, recordings by default | Free |
| Tellie | Word matching (vendor claim) | "Presenter Magic": live Keynote speaker notes for the current slide, Keynote 14 and 15, Pro only. "Keynote today, PowerPoint soon" | not read | Free basic |
| Avocado | not read | Drop in a PowerPoint or Keynote file; a "Follow Slides" mode is mentioned but not described | not read | Free tier |
| NotchPrompt (Arain) | "Word tracking" per a third-party listing | v2.0 imports PowerPoint notes, splits scripts into pages | "Invisible during Zoom, Teams, Meet and OBS screen shares" | Free beta |
| saif0200/notchprompt | None | None | Privacy Mode via `NSWindow.SharingType`, described as "best-effort/app-dependent" | Free |
| EyeLine (Smith) | None | None | None claimed | None; $0.99 |

Sources:
- Textream modes, .pptx import, hide option, Homebrew and App Store distribution, macOS 15+ **[fetched]** — [GitHub README](https://github.com/f/textream); releases v1.5.2 (8 May) to v1.8.0 (25 Nov), notarised since v1.6.4 (9 Aug), Mac App Store prep in v1.7.0 (22 Aug), iPhone/iPad app **[fetched]** — [Releases](https://github.com/f/textream/releases).
- Notchie claims **[fetched]** — [Mac App Store](https://apps.apple.com/us/app/notchie/id6756745307?mt=12); trial terms and heise's "five-minute demo" **[snippet]** — [heise](https://heise.de/-11225629).
- Moody claims **[snippet]** — [moody.mjarosz.com](https://moody.mjarosz.com/).
- NotchPrompter (Pomykała) features **[fetched]** — [GitHub](https://github.com/jpomykala/NotchPrompter); site claim **[snippet]** — [notchprompter.com](https://notchprompter.com/), [presentations page](https://notchprompter.com/teleprompter-for-presentations/).
- CueNotch, Mootch, Aira, GlassCue, Notch Prompter, EyeLine **[fetched]** — Mac App Store pages linked in section 1.
- magnram and saif0200 details **[fetched]** — [magnram](https://github.com/magnram/notchprompter), [saif0200](https://github.com/saif0200/notchprompt).
- Tellie Presenter Magic, Avocado slides **[snippet]** — [Tellie presenters](https://tellieapp.com/presenters), [Avocado](https://avocadonotch.com/blog/macbook-notch-apps).
- Which apps match words versus follow pace: Tellie's blog says Tellie, NotchPrompter and CueNotch match words while Moody and Notchie scroll as you talk; ShareSpeak says NotchPrompter only starts and stops. These are vendors describing rivals and they disagree **[snippet]** — [Tellie blog](https://tellieapp.com/blog/best-teleprompter-apps), [ShareSpeak](https://sharespeak.co/best-teleprompter-mac).
- NotchPrompt v2.0 PowerPoint import, invisibility claim **[snippet]** — [Product Hunt](https://www.producthunt.com/products/notchprompt).

**Does capture hiding really work on macOS 15/26+?**
- Developer reports say ScreenCaptureKit ignores `NSWindow.sharingType = .none` on macOS 15+ and the window is still captured — [Tauri issue #14200](https://github.com/tauri-apps/tauri/issues/14200), [Electron issue #48258](https://github.com/electron/electron/issues/48258); contradicted by teleprompter and notes vendors who say it still works — [CueNotch blog](https://cuenotch.com/blog/ghost-mode-invisible-teleprompter-screen-sharing), [ShowNotes](https://shownotes.app/notes-invisible-to-screen-share/) **[all snippet]**.
- One open-source "Eyeline" states its hide option was tested only on macOS 27.3 with `screencapture` and ScreenCaptureKit, other recorders untested **[fetched]** — [fernandodenitto/eyeline](https://github.com/fernandodenitto/eyeline).
- User reports conflict: a Product Hunt reviewer said Notchie does not show in Loom while the free NotchPrompter does; another reviewer said Notchie "shows blank when sharing the screen on google meet" **[snippet]** — [Product Hunt, Notchie](https://www.producthunt.com/products/notchie).
- A competitor comparison page warns that macOS cannot guarantee a window stays off a recording and tells buyers to test with their own call app **[snippet]** — [Capa the Notch](https://capathenotch.tech/en/compare/notch-teleprompter/).

### Inferences
- "Invisible to screen sharing" is table stakes in marketing copy, yet no vendor was found publishing a tested per-app, per-macOS matrix. The plan's verified capture matrix would be a real, if modest, differentiator, and an honesty angle none of the rivals use.
- Live PowerPoint current-slide notes looks unclaimed. Live Keynote sync exists only in Tellie Pro (vendor claim). This is the clearest functional gap, but it serves presenters, a narrower group than the creators who drive this category.
- On-device recognition is already the norm (Mootch and Aira use Whisper models; GlassCue and magnram use Apple speech), so "nothing leaves your Mac" will not stand out.

### Gaps
- Could not verify which products use Apple's newer SpeechAnalyzer API.
- Vendor claims about word-level tracking were not tested by me or by any independent reviewer I could read.
- No independent, tested capture matrix was found for any product.

---

## 3. Traction signals

### Takeaway
Free open source holds the visible traction (Textream at 4.6k stars); paid apps show very weak public signals, with not one Mac App Store listing having enough ratings to display a score. No revenue, sales or download figure was found for any product.

### Cited Findings
- Textream: 4,563 stars, 344 forks (19 Dec 2026) — [GitHub](https://github.com/f/textream). Press: Caschys Blog (stadt-bremerhaven.de), Habr, abit.ee, Softpedia **[snippet]** — [Caschys Blog](https://stadt-bremerhaven.de/?p=1320586), [Habr](https://habr.com/ru/articles/1001578), [Softpedia](https://mac.softpedia.com/get/Utilities/Textream.shtml).
- saif0200/notchprompt: 1,405 stars, 112 forks, last push 25 Mar 2026 (19 Dec 2026) — [GitHub](https://github.com/saif0200/notchprompt).
- NotchPrompter (Pomykała): 728 stars, 46 forks (19 Dec 2026) — [GitHub](https://github.com/jpomykala/NotchPrompter). Press: Korben.info, Softpedia **[snippet]** — [Korben](https://korben.info/en/notchprompter-teleprompter-mac-notch.html).
- Notchie: #4 Product of the Day on Product Hunt, December 2025; about 355 followers and one review on its PH page; a 4.0 launch listed for 19 Nov 2026 (figures as returned by search, Dec 2026) **[snippet]** — [Product Hunt](https://www.producthunt.com/products/notchie), [apps.deals](https://blog.apps.deals/best-teleprompter-apps-mac). Setapp rating about 90% from roughly 42 ratings **[snippet]** — [Setapp reviews](https://setapp.com/apps/notchie/customer-reviews). Press: heise online **[snippet]** — [heise](https://heise.de/-11225629). Mac App Store: no rating shown, one visible review (19 Dec 2026) **[fetched]** — [MAS](https://apps.apple.com/us/app/notchie/id6756745307?mt=12).
- Moody: covered by TrustedReviews ("This app turns your MacBook's notch into something very useful") **[snippet]** — [TrustedReviews](https://www.trustedreviews.com/news/this-app-turns-your-macbooks-notch-into-something-very-useful). PH upvotes not found.
- NotchPrompt (Arain): 7 upvotes and 1 comment on Product Hunt, #22 of the day, launch 20 Feb 2026 **[snippet]** — [hunted.space](https://hunted.space/product/notchprompt). An independent-looking review scored it 7.7/10 **[snippet]** — [MakerStack](https://makerstack.co/reviews/notchprompt-review/).
- CueNotch: no rating shown; three reviews visible (19 Dec 2026) **[fetched]** — [MAS](https://apps.apple.com/app/cuenotch/id6760926058).
- Mootch, Aira, GlassCue, Notch Prompter, EyeLine (Smith), Eyeline (Canopus): no rating shown, no reviews (19 Dec 2026) **[fetched]** — MAS pages linked above.
- Cyclop (multi-purpose notch panel): 400 stars — [GitHub](https://github.com/akalikbergenov/cyclop).

### Inferences
- Paid notch teleprompters look like small businesses at best. A #4 Product of the Day launch and Setapp placement produced only ~42 Setapp ratings and one MAS review for Notchie in a year. This does not prove low revenue (direct sales are invisible), but nothing suggests a breakout.
- GitHub stars show strong curiosity for a free tool; they do not show willingness to pay.

### Gaps
- No revenue, MRR, unit sales or download numbers found for any product. Developers' X or Indie Hackers posts could not be searched effectively.
- Product Hunt upvote counts for Notchie, Moody and Textream not obtained (site blocked).
- No Reddit or Hacker News thread was surfaced by search; I cannot say whether none exist or search simply missed them.

---

## 4. What users complain about or ask for

### Takeaway
The recurring complaints are reliability (bugs, lost scripts, breakage on macOS 26), voice tracking that loses its place or stalls, inconsistent behaviour in screen sharing, thin documentation, and price resistance around $29.

### Cited Findings
- Notchie, MAS review "Super buggy" (12 Mar): "barely works" on macOS Tahoe 26, could not press Enter in the editor, play showed default text instead of the user's script, reviewer suspects poor maintenance **[fetched]** — [MAS](https://apps.apple.com/us/app/notchie/id6756745307?mt=12).
- Notchie's MAS build is version 2.1 dated 1 Jan while its site advertises 4.0 and Setapp lists 3.2, so MAS buyers appear to be on an old build **[fetched + snippet]** — [MAS](https://apps.apple.com/us/app/notchie/id6756745307?mt=12), [notchie.app](https://www.notchie.app/).
- Notchie on Setapp: "works sometimes, but it is far too inconsistent and keeps breaking"; "deletes entries and doesn't work with other video recording apps"; "desperately needs a detailed user guide"; "shows blank when sharing the screen on google meet" **[snippet]** — [Setapp reviews](https://setapp.com/apps/notchie/customer-reviews), [Product Hunt](https://www.producthunt.com/products/notchie).
- Price: a commenter said the $29 price "feels a bit high"; heise called it not exactly cheap but praised the one-time model **[snippet]** — [Product Hunt](https://www.producthunt.com/products/notchie), [heise](https://heise.de/-11225629).
- A Product Hunt commenter called Notchie "a ripoff of Moody Prompter" (one user's opinion) **[snippet]** — [Product Hunt](https://www.producthunt.com/products/notchie/alternatives).
- CueNotch, 4-star review (1 Jun): Pro-status display bug and weak voice tracking, fixed by reinstalling **[fetched]** — [MAS](https://apps.apple.com/app/cuenotch/id6760926058).
- Textream GitHub issues **[fetched]** — [issue search](https://github.com/f/textream/issues?q=is%3Aissue+screen+sharing+OR+recording+OR+visible+OR+hide):
  - #171 (open, 9 Dec 2026): word tracking "loses position permanently" in Chinese after about 5 characters of divergence (skip, paraphrase, restart).
  - #55 (closed 27 Aug 2026): voice recognition froze every 58 seconds in word-tracking mode.
  - #129 (open, 5 Oct 2026): crash with Bluetooth headset microphone.
  - #112 (closed): app exited after Play when another recorder was active.
  - #9 (open since 13 Feb 2026): request for third-party streaming speech recognition.
  - #43 (open): keyboard shortcuts for hands-free filming (next page, restart).
  - #39 (open): hide or de-emphasise bracketed stage directions.
  - #89 (open): settings hard to discover on first launch.
- Textream requires macOS 15, "which excludes users staying on Sonoma" **[snippet]** — [CueNotch blog](https://cuenotch.com/blog/best-macbook-notch-teleprompter-apps-2026).
- Textream's README admits recognition may send microphone audio to Apple depending on Mac and language **[fetched]** — [GitHub](https://github.com/f/textream).

### Inferences
- The exploitable weaknesses are quality ones: tracking that survives ad-libs, skips and restarts; mic sharing with call apps and Bluetooth headsets; working on the newest macOS on day one; a clear user guide. The plan's aligner rules and test bar target exactly these.
- Users compare within the niche and switch ("beat three other notch teleprompters"), so quality can win a buyer, but loyalty is low.
- A no-trial paid app runs against the grain: the leaders are free or offer trials, and the top complaint is reliability, which is what a trial lets a buyer check.

### Gaps
- Sample is small: roughly a dozen user comments in total, several second-hand through search snippets.
- No Reddit, HN or X complaints could be read.

---

## 5. Saturated or trending? Timeline of the wave

### Takeaway
The niche went from near-empty to crowded inside 12 months: the earliest dated product found is Notchie (31 Dec 2025), and at least 30 notch teleprompters (apps plus repos) with a 2026 creation or release date were found. It is still attracting entrants monthly, and the price floor is already zero.

### Cited Findings
- Earliest dated launches: Notchie v1.0 on 31 Dec 2025 — [MAS](https://apps.apple.com/us/app/notchie/id6756745307?mt=12); aliarain/notchprompt repo 1 Jan 2026; Moody on Product Hunt 30 Jan 2026 **[snippet]** — [Product Hunt](https://www.producthunt.com/products/moody-notch-prompter/launches); Notchy repo 7 Feb 2026; Textream repo 8 Feb 2026; saif0200/notchprompt 16 Feb 2026 — GitHub search API ([Textream](https://github.com/f/textream), [notchprompt](https://github.com/saif0200/notchprompt)).
- Spring 2026 MAS wave: Mootch 16 Mar, CueNotch ~Mar, Notch Prompter 7 Apr, GlassCue 24 Apr, Aira 9 May — MAS pages linked in section 1.
- Second half of 2026: cueflow (Jun), snap-teleprompter (Jun), HudsonNicoletti/Textream (Jul), Cyclop (Aug), Teleprompter Island Mac build (22 Sep), magnram NotchPrompter (Sep), Capa the Notch (Sep), Eyeline by Canopus Labs (15 Oct), glance (Oct), omniomo Eyeline 0.1.0 (27 Nov), Notchie 4.0 (19 Nov) — GitHub search API and [Canopus listing](https://apps.apple.com/us/app/eyeline-video-teleprompter/id6820614333), [omniomo release](https://github.com/omniomo/eyeline/releases/tag/v0.1.0), [insidethebox](https://www.insidethebox.dev/work/teleprompter-island).
- Still active in December 2026: Mootch 2.3.1 (≈17 Dec), Textream v1.8.0 (25 Nov), CueNotch 4.3.6 (4 Nov) — MAS and [Textream releases](https://github.com/f/textream/releases).
- Stalled or abandoned: Aira (no update since 26 May), saif0200/notchprompt (no push since 25 Mar), Notch Prompter (Aug), aliarain/notchprompt (May) — MAS pages and GitHub search API.
- Pricing spread found: free (Textream, Mootch, Aira, Notchy, magnram, NotchPrompter via GitHub), $0.99, $3.99, $4.99, $9.99, $14.99, $29.99 (Notchie, CueNotch lifetime, Notch), $39 (Moody), and subscriptions at $7.99/week (CueNotch) or $7.99/month and $79.99/year (Avocado) — sources in section 1.
- A Zoom Community guide dated June 2026 recommends placing the script near the webcam and using a prompter with a capture-hiding option, a sign the pattern has reached mainstream advice **[snippet]** — [Zoom Community](https://community.zoom.com/meetings-2/how-to-use-a-teleprompter-on-zoom-even-while-you-share-your-screen-mac-and-windows-81068).

### Inferences
- Saturated on supply, unproven on demand. Counting conservatively: about 18 dedicated store or direct apps and 12+ dedicated repos launched between 31 Dec 2025 and Dec 2026.
- Eyeline's $9.99 entry price sits in the middle: above five free voice-follow apps and three sub-$5 apps, level with GlassCue, below Notchie, CueNotch lifetime and Moody. Price alone is not a wedge.
- Churn is high (several apps stalled within three months), so sustained maintenance would by itself place a product in the top third.
- Direct-only, no-trial distribution forgoes the two discovery channels rivals lean on (Mac App Store search and free GitHub downloads).

### Gaps
- Could not confirm whether any notch teleprompter predates December 2025 (jpomykala's repo date and Moody's first version are unknown; the Product Hunt slug "moody-4" may hint at earlier releases or be a naming artefact).
- No search-volume or market-size data was gathered in this scope.

---

## 6. Is "Eyeline" already taken?

### Takeaway
Yes, heavily. At least eight products named Eyeline/EyeLine exist, six of them Mac teleprompters, including two on Apple's stores, and Netflix's VFX company trades as "Eyeline" with a 2026 US trademark filing reported. The name is a serious collision and should be reopened despite the plan marking it as decided.

### Cited Findings
- **EyeLine: Notch Teleprompter** — Mac App Store, James R.C. Smith, $0.99, macOS 15.6+, © 2026. Same name, same category, same notch concept **[fetched]** — [Mac App Store](https://apps.apple.com/us/app/eyeline-notch-teleprompter/id6759300751?mt=12).
- **Eyeline: Video Teleprompter** — Canopus Labs Ltd (UK). v1.0 on 15 Oct, v1.1.2 on 6 Nov (2026). iPhone, iPad, Vision, Watch, and runs on Apple-silicon Macs with macOS 26 ("Not verified for macOS"). Voice-follow, on-device recognition. Free with Pro at $4.99/month, $29.99/year, $59.99 lifetime **[fetched]** — [App Store](https://apps.apple.com/us/app/eyeline-video-teleprompter/id6820614333).
- **Eyeline (Grasscove LLC / Kyle Browning)** — a Mac App Store app that turns an iPhone or iPad into a Mac camera; site geteyeline.app; bundle ID com.grasscove.eyeline.mac.audio for its mic add-on **[fetched]** — [GitHub](https://github.com/kylebrowning/eyeline-mic).
- **fernandodenitto/eyeline** — "The teleprompter that lives under your camera": native macOS notch prompter, on-device voice pacing, slide cues, MCP server, MIT, v1.2.0, macOS 26+, 0 stars **[fetched]** — [GitHub](https://github.com/fernandodenitto/eyeline).
- **byteKumar/EyeLine** — "A Mac teleprompter that hangs from the notch, right under your camera. Hidden from screen shares, with a glow that follows your voice." MIT, macOS 14+, 0 stars **[fetched]** — [GitHub](https://github.com/byteKumar/EyeLine).
- **omniomo/eyeline** — "a Mac menu bar teleprompter that follows the words you say", slide-based prompting, screen and camera recording; v0.1.0 published 27 Nov **[fetched]** — [GitHub](https://github.com/omniomo/eyeline/releases/tag/v0.1.0).
- **atmexa-hub/eyeline** and **HarshSharma-28/eyeline** — further teleprompter repos with the name (one for people recording lessons, one cross-platform) **[snippet]** — [atmexa-hub](https://github.com/atmexa-hub/eyeline), [HarshSharma-28](https://github.com/HarshSharma-28/eyeline).
- **Trademarks:** "EYELINE STUDIOS" application serial 90033377, filed 2 Jul 2020 by Eyeline Studios, Inc., covering software-related classes **[snippet]** — [alter.com](https://alter.com/trademarks/eyeline-studios-90033377). A trademark-filing report says "EYELINE" (serial 99612406) was filed on 23 Jan 2026 and ties it to Netflix merging Scanline VFX and Eyeline Studios under the single name "Eyeline" in October 2025 **[snippet; applicant not confirmed from USPTO]** — [GleanMark](https://gleanmark.com/insights/monthly-filing-trends-january-2026).

### Inferences
- A sixth Mac teleprompter called Eyeline would be unsearchable: a buyer typing "Eyeline teleprompter" lands on a $0.99 Mac App Store app or the Canopus app first. Canopus Labs and James Smith both have prior commercial use in the same category.
- The Netflix filing is the larger legal exposure if its classes cover downloadable software; that needs a check of the actual USPTO record.
- The shared name across so many independent projects suggests AI coding tools propose "Eyeline" for this brief, so more are likely to appear.

### Gaps
- No direct USPTO, EUIPO or UKIPO lookup was possible; status, classes and applicant of serials 90033377 and 99612406 are unverified.
- Could not open geteyeline.app or the Canopus Labs site; no check of domain availability or of whether either party has filed its own mark.
- Did not search non-US App Stores for further same-name apps.
