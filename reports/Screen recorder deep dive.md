# Screen recorder deep dive

*20 December 2026. Follows the market overview in `Mac app build options.md`, where a screen recorder with automatic zoom was option 2.*

## Verdict

**Don't build a general screen recorder with automatic zoom.** This was the option with the best revenue evidence, and the evidence is real, but it points the wrong way:

- **The paid apps in this niche are shrinking, not growing.** The two biggest independents with verified revenue each fell about 85% from their 2026 peak to November.
- **Seven of them are listed for sale.** That includes the top three Mac apps by verified revenue.
- **The niche is flooded.** I count at least 30 Mac recorders that sell "zooms in where you click", most launched in the last 18 months.
- **Two free open-source versions now exist**, each with about 26,000 GitHub stars.

My earlier overview said this was "the one category where several independent paid products are earning". That was true on 12-month totals. The monthly figures show most of that money was earned in the first half of the year.

## The revenue, month by month

Verified revenue from TrustMRR public profiles, in US dollars. These are payment-provider figures, so App Store sales are not included.

| App | Platform | Last 12 months | 2026 peak month | November 2026 | For sale at |
|---|---|---|---|---|---|
| Screen Charm | Mac | $41,782 | $6,407 (June) | $954 | $30,000 |
| ScreenSage Pro | Mac | $38,543 | $6,253 (January) | $875 | $500,000 |
| ScreenSnap Pro | Mac + Windows | $14,306 | $4,268 (July) | no data after August | – |
| CursorClip | Mac | $10,762 | $1,613 (April) | $1,062 | $20,000 |
| Screen Movie | Mac | $8,314 | $3,582 (August, launch) | $431 | $33,000 |
| Screeny (mockups and demos) | Mac + iOS | $7,939 | $1,735 (October) | $1,730 | $54,000 |
| autozoom | Mac + Windows | $3,472 | $785 (August) | $79 | $10,000 |
| DemoPolish | Web | $1,939 | $353 (August) | $195 | – |
| ScreenSmooth | Chrome extension | $1,538 | $481 (March) | $0 | $4,700 |
| ScreenBuddy | Windows | $1,350 | $282 (August) | $216 | – |
| Screenshow | Mac | $654 | $300 (October) | $0 | – |
| ScreenCursor | Mac | $600 | $499 (September) | $49 | – |
| ScreenGaze | Mac | $366 | launched November | $63 | – |
| WindowShot | Windows | $198 | $109 (August) | $27 | – |
| BlitzRecorder, Screenforge, ScreenLens, ScreenX | Mac | $0 | – | $0 | – |

What the table shows:

- **Combined decline.** The six Mac apps with a full row above (Screen Charm, ScreenSage Pro, CursorClip, Screen Movie, Screeny, autozoom) earned $11,129 between them in June and $5,131 in November, even though Screen Movie had launched in between.
- **Audience did not protect anyone.** Screen Charm's founder has about 11,000 followers on X and the site had 18,607 visitors in the last 30 days, for $1,092 of revenue. Screen Movie's founder has about 27,000 followers; revenue fell from $3,582 to $431 in three months.
- **Launch spike, then decay.** Screen Movie, autozoom and ScreenCursor all peaked in their first or second full month. These are one-time-price apps, so revenue depends on a constant flow of new buyers.
- **Only Screeny is growing**, and it is a different product: it turns screenshots and recordings into device mockups and 3D scenes for app marketing.
- **Many earn nothing.** Four listed Mac recorders show $0.

## Why it is falling

1. **Screen Studio created the opening, and everyone saw it.** Screen Studio is the app the niche copies. Review sites report it stopped selling its one-time licence to new buyers and now costs about $9 a month billed yearly, or $29 monthly. "Screen Studio without the subscription" became the pitch for dozens of apps at once.
2. **The free versions arrived.** OpenScreen (MIT licence, about 26,000 GitHub stars) calls itself a free alternative to Screen Studio. On Homebrew, 511 of its 726 yearly installs came in the last 30 days. Cap (about 26,000 stars) had 4,028 installs in the year. Recordly, also open source, had 829.
3. **The feature is no longer hard.** Automatic zoom on click, a smoothed cursor and a background are now a known recipe. New entrants ship it within weeks.

## How crowded it is

**Homebrew installs, last 365 days** (developer-heavy audience):

| App | Installs | Last 30 days | Price |
|---|---|---|---|
| OBS | 65,846 | 15,446 | Free |
| CleanShot X | 9,163 | 2,041 | About $29 once |
| Loom | 6,612 | – | Subscription |
| Kap | 5,489 | 184 | Free |
| Cap | 4,028 | 1,052 | Free, paid cloud |
| Screen Studio | 2,106 | 503 | Subscription |
| Recordly | 829 | 204 | Free |
| OpenScreen | 726 | 511 | Free |
| ScreenKite | 684 | 294 | Paid |
| Camtasia | 547 | 162 | $299.99 |
| Tella | 129 | 20 | Subscription |

Screen Studio itself gets about 2,100 Homebrew installs a year. Its three free rivals together already exceed that.

**New auto-zoom recorders on MacPip alone:** Demo Recorder Ultra ($29.99), Reel by Desktop Goods ($39), Reel (free, Pro $39), SmoothCapture (free, Pro $49), Lens ($9.99 a month or $99), ScreenOtter (free, $49), MotionShine (free, Pro $49), ScreenToast (from $4.92 a month), Smooth Recorder ($19), Glisio ($79), Cuttle (Pro €9.99).

**Established paid products:** FocuSee ($59.99–$99, on Setapp at 92%), ScreenFlow ($169; 177,938 lifetime MacUpdate downloads), Camtasia ($299.99), Screenium ($59.99), Capto and iShowU on Setapp.

Across the merged directory list, 109 entries match screen recording. Going down that list and the TrustMRR profiles, at least 30 Mac apps sell the automatic-zoom demo style specifically.

Prices have already been pushed down. The first wave charged $49–$99. The newest entrants charge $19–$39 or are free with a paid tier.

## If you still want something in this space

Three narrower angles. None is strong enough for me to recommend without its own check.

- **App marketing assets, not recording.** Screeny is the one growing profile, at about $1,700 a month. Related tools for App Store screenshots earn small amounts (MakeShots $1,773 and Screenshot Bro $1,382 in 12 months). You publish Mac apps and need these assets yourself, which helps. The ceiling looks low.
- **Windows.** Screen Studio is Mac-only and Windows has few good options. But the two Windows recorders with verified revenue earn about $200 a month (ScreenBuddy) and under $50 (WindowShot), so demand there is unproven, and you prefer Mac.
- **A capture feature inside an existing app.** Adding simple recording to something you already sell costs less than a new product and avoids competing head-on.

## What this means for the list

Three options have now had a deep check, and all three failed for the same reason: a visible niche with any verified revenue fills with 20 to 70 near-identical apps within a year, plus a free one.

| Option | Result |
|---|---|
| Dock companion | Rejected. Revenue sat with one owner; free DockDoor dominates. |
| Download manager | Rejected. No verified revenue; free tools dominate. |
| Screen recorder with auto zoom | Rejected. Revenue real but collapsing; 30+ rivals; free versions. |
| Automatic time tracker, one-time price | Not yet checked. |
| Text expander or per-app volume mixer | Not yet checked. |

The remaining two were ranked lower for a reason, and I would expect the same pattern. A better use of the next check may be to change the question: look for niches where you already have users (file handling from FileCaddy, ambience from SkyDrift) or where the work is hard to copy, instead of niches that show up on revenue leaderboards.

## Limits of this check

- **TrustMRR only shows apps that chose to list.** Screen Studio, FocuSee, Tella and CleanShot X are not on it and are probably much larger. The leaders may be doing well while the followers shrink.
- **Revenue excludes Mac App Store sales**, so apps that sell there look smaller than they are.
- **ScreenSnap Pro's monthly data stops in August.** Its profile still shows $4,653 for the last 30 days, which conflicts with the monthly record. I have treated it as unknown.
- **The causes of the decline are my reading.** The timing fits the arrival of free versions and many clones, but I have no direct evidence of why buyers stopped.
- **No search-volume data**, as before.
- **Screen Studio pricing and GitHub star counts come from search results**, not pages I opened, and sources disagree on details.
- **The count of 30+ is from keyword matching and reading descriptions**, so it is approximate.

## Sources

- TrustMRR public profiles: screen-charm, screensage-pro, screensnap-pro, cursorclip, screen-movie, screeny, autozoom-cross-platform, demopolish, screensmooth, screenbuddy, screenshow, screencursor, screengaze, windowshot, blitzrecorder, screenforge, screenlens, screenx
- Homebrew cask install analytics, formulae.brew.sh (365-day and 30-day)
- MacPip app listings; MacUpdate category listings; Setapp catalogue (see `Mac app directory list.csv`)
- [OpenScreen on AlternativeTo](https://alternativeto.net/software/openscreen/about) and [Hongkiat review](https://www.hongkiat.com/blog/openscreen-screen-studio-alternative/)
- [Cap repository](https://github.com/CapSoftware/cap) and [cap.so](https://cap.so/about)
- [Screen Studio pricing, Supademo](https://supademo.com/blog/screen-studio-pricing) and [Toolradar](https://toolradar.com/tools/screen-studio/pricing)
- [Setapp: Screen Studio alternatives](https://setapp.com/app-reviews/best-screen-studio-alternatives-for-mac)
- [Screen Studio alternatives after the price change, ngram](https://www.ngram.com/blog/screen-studio-alternatives-price-hike)
