# Dock companion deep dive

20 December 2026

## Verdict

**Do not build a general "second Dock with widgets".** I ranked this first in the last two reports; the closer look reverses that. The $50k figures are real, but they belong to one studio that buys dock apps and runs a marketing operation behind them. Everyone else with verified numbers earns between $5 and $219. The product side is also taken: DockDoor Pro sells a full Dock replacement with nearly 50 widgets for $20 across three Macs, fed by a free version with 33,700 Homebrew installs a year.

A dock app is worth building only as a narrow add-on to something you already sell and can already market. Two such angles are at the end.

## What I got wrong before

| Earlier claim | What the deep dive found |
|---|---|
| 21 dock apps, 3 free | About 70 across the six sources, plus 48 on the Mac App Store from three searches. At least nine "second Dock with widgets" products launched in 2026 |
| No big free rival | DockDoor (free, open source, window previews) has 33,715 Homebrew installs in 12 months. The keyword search missed it because its description does not use the word "dock" |
| Two apps at $50k show an open niche | Both are owned by the same studio, AppitStudio, which also owns DockFlow. ExtraDock was acquired in September 2025 (Product Hunt); a LinkedIn post says CoolDock was bought for $25k (unverified) |

## Where the money goes

Verified revenue from TrustMRR profiles, read 19–20 December 2026.

| App | Owner | Price | Last 30 days | Last 12 months | Note |
|---|---|---|---:|---:|---|
| ExtraDock | AppitStudio | $14.99 a year, $37 lifetime per Mac, $116 forever | $9,672 | $51,194 | $1,900–$6,500 a month until October, then $10,377 in November |
| CoolDock | AppitStudio | $14.99 a year, $35 lifetime, $116 forever | $8,428 | $49,090 | Listed since June 2026; 95% profit margin reported |
| DockFlow | AppitStudio | $9.99 a year, $21–$60 lifetime | $1,164 | $16,295 | Declining from $1,861 in January |
| lumabar (Windows) | Solo | $5.99 once | $9,595 | $26,635 | $21,629 of it in November; put up for sale at $25,000 on 14 December |
| DeskDash | Solo | €10 once | $286 | $2,647 | Falling since August |
| DockKitty (Dock pet) | Solo | Free with in-app purchases | $100 | $2,274 | Mac App Store; for sale at $12,000 |
| LocalDock | Solo | $19 once | $0 | $456 | For sale at $3,000 |
| DockLockr | Solo | $9.99 once | $49 | $219 | |
| DockMagic | Solo | $12.99–$60 lifetime | $75 | $75 | Second Dock with widgets, launched September 2026 |
| NiceDock | Solo | $4.99 once | $0 | $5 | Dock plus notch |
| Dock Bar | Solo | $0.99 a month | $0 | $0 | Launched 16 December 2026 |

The founder's TrustMRR page shows seven products and $162,462 in total verified revenue. Three dock apps account for about $124,000 of it.

**What the leader does that followers do not.** Its profiles list SEO, a blog, a newsletter, Instagram and LinkedIn as channels. A Starter Story profile says it posts across Instagram, TikTok, YouTube and Facebook and reinvests revenue in Meta ads. ExtraDock's site has search landing pages such as "show Dock on all screens", an exit-intent discount, and a bundle. The lifetime licence includes only one year of updates, so buyers pay again.

## The product field

| Product | What it is | Price | Signal |
|---|---|---|---|
| DockDoor Pro | Full Dock replacement: window previews with 20+ actions, file tray, nearly 50 widgets, community widget marketplace, profiles | $20 once for 3 Macs | Free DockDoor: 33,715 installs a year. Pro: 421, of which 185 in the last 30 days. Updated 19 December |
| ExtraDock 5 | Unlimited extra docks on any screen or edge, widgets, a Dock pet, snow and firework effects | $37 lifetime | 861 Homebrew installs a year; sales come from elsewhere |
| CoolDock | Second Dock with 130+ widgets, including revenue and analytics widgets for founders | $35 lifetime | Not on Homebrew |
| Magic Dock | 76 widgets, 14 themes, workspaces | $9.90 lifetime | New on MacPip |
| Ganella | Replacement Dock with live widgets on app icons | $9.99 once | 27 launch votes |
| ZincWolf Dock | Liquid Glass Dock replacement with widgets | $19.99 once | New on MacPip |
| Dockspace | Widgets in the Dock, from the Wallspace team | $9.99 once | 424 installs a year, 21 in the last 30 days |
| uBar | The long-standing taskbar-style replacement | $39 | 30,331 MacUpdate downloads, rated 3.4 of 5 |
| Sidebar | Dock alternative in Setapp | Setapp | Rated 71%, low for Setapp |

A newcomer at $9.99 already has four rivals at that price, and the best-equipped product costs $20 for three Macs.

## What demand looks like

- **Small on Homebrew.** Every paid dock app is under 1,600 installs a year. For comparison, Rectangle has 137,000.
- **The job people search for is multi-monitor.** ExtraDock's only search landing page is "show Dock on all screens", and a MacRumors thread on the same problem appeared in the search results. Five small apps already target it: Dlock, Dock Whistle, More Docks, HiDock and DockLockr.
- **Spiky, not steady.** lumabar earned 81% of its revenue in one month and was listed for sale two weeks later. ExtraDock's November was 59% above its previous best month.
- **No search-volume data.** Semrush has no credits left, so query volumes are still unmeasured.

## Risks specific to this product

- **Apple.** A second Dock is an ordinary floating window and needs no private APIs, so it is unlikely to break. Window previews and window actions need Screen Recording and Accessibility permissions, which one CoolDock testimonial names as a complaint about rivals. This is from general platform knowledge; nothing was tested.
- **Widget upkeep.** Leaders advertise 50 to 130 widgets, many tied to outside services such as Stripe, Shopify and GitHub. Matching that is ongoing work, not a one-off build.
- **Price pressure.** The floor is $9.90 lifetime and a free open-source base exists.

## If you still want a dock product

Both angles are judgements, not findings.

1. **Dock decorations as an add-on to an ambience app.** ExtraDock ships snow, fireworks and a Dock pet as features, DockKitty earned $2,274 from a Dock cat alone, and Season Jar sells snow that piles on the Dock. This is a small feature set, sold to people who already bought a desktop-ambience app. I am assuming SkyDrift is that kind of app.
2. **Windows.** lumabar's $26,635 in under three months at $5.99 came from X, Threads and TikTok. The fade after one month suggests a launch spike more than a business.

## What I would do instead

Go back to the next two options from the market overview, a native download manager or a screen recorder, and give each this same check before committing. The lesson from this one is that verified revenue in a niche can sit entirely with one well-marketed owner.

## Limits

- **Revenue is partial.** TrustMRR shows only connected payment providers. DockDoor Pro, uBar, Magic Dock, Ganella and ZincWolf publish nothing, so their sales are unknown and could be meaningful.
- **Ad spend is hidden.** AppitStudio's Meta ad costs are not public; only CoolDock's 95% margin is reported.
- **No user-complaint evidence.** A search for Reddit reviews of ExtraDock and CoolDock returned none; the quotes on their sites are their own selections.
- **Mac App Store sales are invisible.** The search API returned no rating counts for Mac apps.
- **Acquisition and marketing details** come from search summaries of Product Hunt, LinkedIn and Starter Story, not the pages themselves.

## Sources

- [ExtraDock](https://trustmrr.com/startup/extradock), [CoolDock](https://trustmrr.com/startup/cooldock), [DockFlow](https://trustmrr.com/startup/dockflow), [lumabar](https://trustmrr.com/startup/lumabar) and [founder page](https://trustmrr.com/founder/mazuzasaf) on TrustMRR
- [extradock.app](https://extradock.app/), [cooldock.app](https://cooldock.app/), [pro.dockdoor.net](https://pro.dockdoor.net/), [getdockspace.app](https://getdockspace.app/)
- [Starter Story: AppIt Studio growth channels](https://www.starterstory.com/businesses/appit-studio/growth-channels) and [five micro apps interview](https://www.starterstory.com/stories/how-i-make-10k-month-building-5-micro-apps)
- [Product Hunt: ExtraDock 4.0](https://www.producthunt.com/p/extradock/extradock-4-0)
- [MacRumors thread on multi-monitor Dock](https://forums.macrumors.com/threads/i-fixed-my-lifelong-issue-with-macos-dock-multi-monitor-setup.2447058)
- MacPip app pages, Setapp catalogue, MacUpdate listings and Homebrew install counts, as in `Mac app directory list.csv`
