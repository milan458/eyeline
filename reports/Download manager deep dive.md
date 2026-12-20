# Download manager deep dive

*20 December 2026. Follows the market overview in `Mac app build options.md`, where a native download manager was option 3.*

## Verdict

**Don't build a general download manager for Mac.** The data does not support it as a paid product:

- **Nobody is visibly making money from one.** I found no Mac download manager with verified revenue on TrustMRR. In the Dock check there were at least two apps near $50k a year; here there are none.
- **Demand for the plain product is small.** The most-installed pure download manager on Homebrew gets about 11,000 installs a year. The free Dock tool that sank the last option gets 33,715.
- **The free tools are strong and getting stronger.** Gopeed (about 27,000 GitHub stars) and AB Download Manager (13,000–20,000) are free, open source and run on Mac. Motrix has been rewritten and is actively released.
- **The native gap I described earlier has closed.** At least five native or near-native Mac download managers launched on MacPip recently, two of them free and one at $9.99.
- **The part people do pay for is video downloading**, and that part cannot go on the Mac App Store and carries real legal exposure.

My earlier overview moved this option up because Motrix was spiking on Homebrew and the incumbents looked old. Both observations were true, but the spike went to a free rewrite, not to an opening for a paid app.

## Where the usage actually is

Homebrew installs over the last 365 days. Homebrew users are mostly developers, so read these as relative sizes, not market totals.

| Group | Tool | Installs, 365 days | Last 30 days | Price |
|---|---|---|---|---|
| Command line | yt-dlp (video) | 724,394 | – | Free |
| Command line | wget | 317,868 | – | Free |
| Command line | aria2 (the engine inside most download managers) | 149,861 | – | Free |
| Command line | gallery-dl | 36,168 | – | Free |
| Torrent app | Transmission | 34,527 | – | Free |
| Download manager | Motrix | 11,085 | 4,599 | Free |
| Video app | Downie | 9,559 | 3,510 | $19.99 once, or Setapp |
| Download manager | JDownloader | 5,876 | 595 | Free |
| Download manager | Free Download Manager | 3,247 | 306 | Free |
| Download manager | Folx | 2,083 | 102 | Free; Pro $19.95 |
| Video app | Open Video Downloader | 1,633 | – | Free |
| Video app | 4K Video Downloader Plus | 1,570 | – | Freemium |
| Video app | ClipGrab | 1,224 | – | Free |
| Download manager | Ghost Downloader | 529 | 322 | Free |
| Download manager | Progressive Downloader | 375 | – | Free |
| Download manager | Persepolis | 117 | – | Free |
| Download manager | FluxDown | 107 | 107 | Free |
| Download manager | Leech (Many Tricks) | 43 | – | Paid |

Three things stand out:

1. **Video downloading dwarfs file downloading.** yt-dlp alone has about 65 times the installs of the top download manager app.
2. **Every pure download manager with meaningful installs is free.** The paid ones (Folx Pro, Leech) are at the bottom and falling. Folx had 102 installs in the last 30 days against a yearly average of about 174 a month.
3. **The only paid app with real pull is Downie**, a video downloader, and its last-30-day figure (3,510) is running at more than four times its yearly average. Homebrew as a whole is running at about twice its yearly average, so the real rise is roughly double.

MacUpdate tells the same story over a longer period. Folx has 124,800 lifetime downloads and a 4.07 rating, which shows the category once sold. The newer entries are tiny: Motrix 2,764, Flareget ($19.99) 2,583, Harbor (free, native) 166.

## The rivals

### Established

| App | Owner | Price | Position |
|---|---|---|---|
| Folx | Electronic Team (formerly Eltima), a multi-product company | Free; Pro $19.95; on Setapp (95%) | The default "Mac download manager" in most review articles. Usage is fading. Cannot download YouTube video. |
| Downie | Charlie Monroe, solo developer | $19.99 once; $26.99 bundled with Permute; on Setapp (98%) | Owns paid video downloading on Mac. Claims 1,200+ supported sites. Sold direct and through Setapp. |
| Pulltube | – | On Setapp (97%) | Second paid video downloader on Setapp. |
| JDownloader | Community project | Free | Java, ugly, but unmatched for file-hosting sites and link lists. |
| Free Download Manager | – | Free | Cross-platform, includes torrents. |
| Download Shuttle | FIPLAB | Free, Mac App Store | Minimal native app, updated early 2026. Rated 2.25 on MacUpdate. |

### Free open source, cross-platform

| App | Signal | Note |
|---|---|---|
| Gopeed | About 27,000 GitHub stars | HTTP, torrent and magnet in one app; universal Mac build; browser extension. |
| AB Download Manager | 13,000–20,000 GitHub stars depending on source | Android, Windows, Linux and Mac. |
| Motrix → Motrix Next → Rayburst | Motrix cask at five times its normal month (Homebrew overall is at about two times) | The original Electron app stalled. A ground-up rewrite called Motrix Next shipped through version 3.9.7 and has since been renamed Rayburst. Active releases, including Mac fixes. |

### New native entrants (MacPip launches)

| App | Built with | Price | Features |
|---|---|---|---|
| Pulli | SwiftUI + Rust | Free forever; Pro $2.50/month, $25/year, $100 lifetime | Chrome extension, torrents, video streams via yt-dlp, AI renaming, command line, MCP server |
| Grabbit | Swift + Rust | $9.99 once | 28 launch votes |
| Downbit | Own Go engine | Free; Pro $19 once | Video and audio |
| Zeno Download Manager | Rust + Tauri | Free | Mac and Windows, yt-dlp |
| Lynx | Native | – | Lives in the notch |
| VORARBEITER | Safari extension | €5.99 | Media downloader |

Pulli is the one that matters most. It is already the "modern, native, does everything" product I had in mind, and its core is free.

## Why the money isn't there

- **Browsers got good enough.** Safari and Chrome resume downloads, and connections are fast. The speed-up from splitting a file into segments, which sold Folx and Internet Download Manager for years, matters far less on modern broadband.
- **The remaining heavy users are technical** and use free tools: aria2, yt-dlp, JDownloader, a torrent client.
- **The feature people still pay for is "save this video"**, which is a different product with different risks (next section).
- **Revenue evidence is absent.** On TrustMRR the nearest matches are browser extensions: one subtitle downloader at $8,049 over 12 months and declining, and a media grabber at $12.98 all-time. I could not find sales figures for Folx or Downie.

## The video downloading problem

If the product is to earn anything it has to download video, and that brings three costs:

1. **No Mac App Store.** Apple's review guideline 5.2.3 says apps should not "include the ability to save, convert, or download media from third party sources" without authorisation. Developers of TikTok and Instagram downloaders report rejections under it. Downie is sold direct and through Setapp. A Mac App Store build of FileCaddy or SkyDrift style would not be possible for the feature that sells.
2. **Legal exposure.** In October 2026 the music industry body IFPI asked the EU to put yt-dlp on its piracy watch list and named four maintainers. The 2020 takedown of youtube-dl was reversed, but there is still no court ruling that settles the question. A paid product with a named publisher is an easier target than an open-source project.
3. **Permanent maintenance.** Sites change their players constantly. Downie's value is that one person has kept 1,200+ sites working for years. A new app either wraps yt-dlp, as Pulli, Zeno and several free apps already do, or takes on that treadmill.

## If you still want something in this space

Two narrower products are more defensible than a general manager. Neither is as strong as the remaining options on the main list.

- **A download organiser, not a downloader.** It watches the Downloads folder and sorts, renames, unpacks and cleans up what arrives. This sits beside FileCaddy, is App Store safe, and has no free dominant rival that I found. I have not checked demand for it, so treat this as an idea, not a recommendation.
- **A Safari-first download manager.** Most rivals lead with a Chrome extension. A native Safari extension with a clean queue could be a small, App Store safe niche at $9.99. VORARBEITER at €5.99 suggests the ceiling is low.

## What I'd do instead

With the Dock companion and the download manager both ruled out, the options left from the overview are:

1. **Screen recorder with automatic zoom**: the one category where TrustMRR shows several independent paid products earning.
2. **Automatic time tracker at a one-time price.**
3. **Text expander or per-app volume mixer.**

Each still needs the same check these two got. The screen recorder has the strongest revenue evidence, so it should go next.

## Limits of this check

- **No search-volume data.** The keyword tool on this account has no units, so demand is inferred from installs and directory counts.
- **Homebrew skews to developers**, who are the people most likely to use command-line tools. Non-technical demand for a simple download manager may be larger than these numbers show.
- **No Mac App Store sales or ranking data** was available. The charts feeds return empty.
- **Downie and Folx revenue is unknown.** Downie may be a good business; I can only show that it is the one paid app with rising usage.
- **GitHub star counts, the Motrix rename, Downie pricing and the guideline wording come from search results**, not from pages I opened directly.
- **Gopeed, AB Download Manager, Neat Download Manager and Pulltube did not appear in my Homebrew data**, so their install counts are missing from the table.

## Sources

- Homebrew cask and formula install analytics, formulae.brew.sh (365-day and 30-day)
- MacUpdate category listings; Setapp app catalogue; MacPip app pages (Grabbit, Pulli, Zeno, Downbit, VORARBEITER)
- TrustMRR public profiles (subtitle-downloader, mediagrabber-pro)
- [Best download managers in 2026](https://dev.to/soroushpng/best-download-managers-in-2026-macos-windows-linux-opb)
- [Electronic Team: best download managers for Mac](https://mac.eltima.com/list-best-download-managers-mac.html)
- [Folx review 2026](https://savedelete.com/article/folx-5-review-how-i-found-my-ultimate-download-helper/)
- [Gopeed star history](https://www.star-history.com/gopeedlab/gopeed)
- [AB Download Manager on AlternativeTo](https://alternativeto.net/software/ab-download-manager/about)
- [Motrix Next repository](https://github.com/AnInsomniacy/motrix-next) and [Neowin on Rayburst](https://www.neowin.net/software/rayburst/)
- [Downie, developer site](https://software.charliemonroe.net/downie/) and [Setapp page](https://setapp.com/apps/downie)
- [IFPI asks EU to list yt-dlp](https://itsfoss.com/news/yt-dlp-ifpi-piracy-watchlist/)
- [GitHub: youtube-dl is back](https://github.blog/news-insights/policy-news-and-insights/standing-up-for-developers-youtube-dl-is-back/)
- [Apple developer forum: guideline 5.2.3](https://developer.apple.com/forums/thread/765340) and [TikTok downloader rejection](https://developer.apple.com/forums/thread/704584)
