# Mac app market overview and build options

20 December 2026. Companion to `Mac app directory list.csv` (15,761 listings) and `TrustMRR desktop app shortlist.md` (verified revenue). This version replaces the earlier one, which covered only three directories.

## What was read

| Source | Listings | What it tells us |
|---|---:|---|
| Homebrew casks (formulae.brew.sh) | 7,025 | Installs in the last 30 and 365 days. The only hard usage numbers, but the audience is developers |
| MacUpdate | 4,970 | Price, rating and lifetime download counts. The 40 most recently updated apps in each of 178 categories, plus category totals |
| MacMenuBar | 1,663 | Names of every menu bar app it lists; descriptions for the newest 158 |
| MacPip | 1,537 | Every app, with price, category and launch votes. New indie launches |
| Setapp | 499 | The curated subscription catalogue, with user ratings. Apps a paid service chose to carry |
| Discover Mac Apps | 67 | Names only |

Not read: AlternativeTo refuses automated visits. The Mac App Store's paid and top-grossing chart feeds returned no entries. Product Hunt is not reachable from this session.

## The market in five facts

1. **Free open-source apps own most everyday utilities.** On Homebrew in the last year: Rectangle (window snapping) 137,000 installs, Maccy (clipboard) 108,000, Stats (system monitor) 181,000, Ice, Hidden Bar and Thaw (menu bar managers) 131,000 between them, AppCleaner and Pearcleaner (uninstallers) 90,000.
2. **AI coding tools are the growth story.** About 155 casks, 5.1 million installs in a year, 19% of all cask installs, and growing faster than Homebrew overall.
3. **Indie launches cluster at $9.99 one-time.** That is the median in most MacPip categories. Screen recording is the exception at about $27.
4. **Setapp's nine "Hot" apps are all old categories:** CleanMyMac, Bartender, CleanShot X, Paste, TextSniper, AlDente Pro, ClearVPN, Spark Mail and Nitro PDF Pro. Buyers pay for polish in a known job, not for novelty.
5. **MacUpdate's biggest categories are file management (702 apps), photo editors (547) and word processing (375).** Its paid leaders are older, higher-priced apps: ScreenFlow at $169, Folx Pro at $20, Typinator at $40.

## Niches compared across sources

"Free leaders" means free apps with large Homebrew install counts. Counts are keyword matches, so they are approximate.

| Niche | New launches (MacPip) | Setapp apps | Homebrew installs, 12 months | Paid leaders | Free leaders | Verdict |
|---|---:|---:|---:|---|---|---|
| Dock apps | 21 (3 free) | 5 | 15,000 | ExtraDock, Cooldock (about $50k each, TrustMRR); uBar $39 | None of size | **Open** |
| Screen recording | 14 (1 free) | 3 | 95,000 | ScreenFlow $169, Screen Studio, Screen Charm $79 | OBS 66,000 | **Open at mid price** |
| Download managers | 3 (2 free) | 1 | 42,000 | Folx Pro $20 (125,000 MacUpdate downloads), Downie | Motrix 11,000 | **Open** |
| Automatic time tracking | 3 (2 free) | 2 | 11,000 | Timing (subscription), OfficeTime $69 | ActivityWatch 4,000 | **Open** |
| Text expansion | 6 (2 free) | 1 | 15,000 | Typinator $40 (171,000 downloads), TextExpander | Espanso 10,000 | Possible |
| Per-app volume and EQ | 11 (2 free) | 0 | 30,000 | SoundSource | FineTune 21,000 | Possible, hard to build |
| Display and brightness | 12 (1 free) | 2 | 158,000 | BetterDisplay, Lunar $23 | MonitorControl 34,000 | Strong incumbents |
| Keep awake | 10 (1 free) | 3 | 111,000 | Lungo | Caffeine, KeepingYouAwake | Free wins |
| Menu bar managers | 4 | 1 | 131,000 | Bartender | Ice, Hidden Bar, Thaw | Free wins |
| Window management | 16 (1 free) | 1 | 169,000 | Moom $18 | Rectangle | Free wins |
| Clipboard | 38 (9 free) | 3 | 142,000 | Paste, Unclutter $24 | Maccy | Crowded, free wins |
| Cleaners and uninstallers | 59 (13 free) | 9 | 218,000 | CleanMyMac | AppCleaner, Pearcleaner | Crowded |
| Dictation | 40 (14 free) | 2 | 110,000 | Wispr Flow, Superwhisper, Voicy | Handy 26,000 | Crowded |
| Screenshots | 41 (14 free) | 6 | 59,000 | CleanShot X, Snagit $39 | Shottr 30,000 | Crowded |
| Notch apps | 48 (8 free) | 6 | 12,000 | NotchNook $15 | Several | Crowded, low demand |
| Break, eye and posture | 5 (1 free) | 1 | 1,000 | Rest Time $13 | — | Little demand |
| Keyboard sounds | 4 | 2 | under 100 | Klack | — | Little demand |

## Options

### 1. Dock companion with live widgets — still first

The only niche with verified five-figure revenue for small one-time apps, few free rivals and no dominant free app. Low Homebrew numbers mean its buyers are not developers; the two leaders sell through search and Instagram. Setapp already carries five dock apps, so that channel accepts them.

### 2. Screen recorder with automatic zoom

Buyers pay the highest prices here and the free leader (OBS) serves a different need. The gap is between free tools and $79–$169 products. It is the largest build.

### 3. Native download manager — moved up

Folx Pro has 125,000 MacUpdate downloads and Downie is in Setapp, yet only three download managers launched on MacPip. The free leader, Motrix, is an Electron app. A native one-time-price app has room.

### 4. Automatic time tracker at a one-time price — new

Timing, the leader, is a subscription. Only three launches on MacPip and a small free alternative. A private, local tracker sold once would be distinct on price alone.

### 5. Text expander or per-app volume mixer — possible

Both have a paid incumbent with real numbers and few new entrants. Raycast's free snippets weaken the first; audio-driver work makes the second hard.

## Changes from the earlier version

- **Break and posture reminders, and keyboard sounds:** dropped. Every source shows very little demand.
- **Download manager:** moved up on MacUpdate and Setapp evidence.
- **AI coding usage trackers:** huge and growing category, but 39 trackers already exist and the tools themselves keep adding usage displays.

## Limits

- **No sales data beyond TrustMRR.** Homebrew counts installs by developers; MacUpdate downloads are lifetime totals, some going back many years; neither is revenue.
- **Mac App Store is missing.** Its paid charts could not be read, so consumer buying there is not reflected.
- **MacUpdate is a sample:** the 40 most recently updated apps per category, not all of its catalogue.
- **Niche counts are keyword matches** and can include unrelated apps.
- **Homebrew's 30-day and 365-day totals disagree** (the 30-day rate is about twice the yearly average), so growth claims here are only relative to that baseline.
