# iPhone and iPad opportunities for a small indie team (research notes)

Research date: 20 December 2026. Scope: under-served iPhone/iPad opportunities, especially ones opened by iOS/iPadOS 26 (September 2025) and iOS/iPadOS 27 (14 September 2026).

## How to read these notes

- **Verified** means I read it on an Apple page (developer.apple.com, apple.com newsroom, support.apple.com) in this session.
- **Reported** means it comes from search-result summaries of press, blogs or forums that I could not open. Treat numbers there as unaudited.
- **Inference** is my own reasoning and is labelled as such.

### Limits of this research

- **Reddit was not reachable at all.** The search tool refuses reddit.com, and no Reddit threads surfaced in open searches. The r/iphone, r/ipad, r/iOSProgramming and r/shortcuts evidence the brief asked for is missing. I substituted MacRumors forum threads (via search snippets), Apple Support Communities and Apple Developer Forums.
- **Fetch was refused by the network proxy for these hosts**, so I relied on search snippets for them: 9to5mac.com, www.macrumors.com, www.macstories.net, techcrunch.com, www.revenuecat.com, appleinsider.com, superframeworks.com, mutatingfunc.github.io, builtforduo.app. They would need to be allowed in the session's network settings to read the originals.
- Hacker News searches returned nothing useful on app wishes.
- No client, company or product names were used in any query.
- Revenue figures for indie apps are almost all founder-reported or third-party estimates.

---

## 1. What the platform now allows

### 1a. iOS/iPadOS 27 (WWDC 8 June 2026, released 14 September 2026)

Verified on Apple's "What's new in iOS 27", "What's new in iPadOS 27", the WWDC26 guides and the iOS 27 update notes:

| Capability | What it is | Notes |
|---|---|---|
| Foundation Models framework, second year | Swift API for the on-device model. Now accepts any model that conforms to the Language Model protocol, including cloud models (Apple names Claude and Gemini). Multimodal prompts (image + text). Vision OCR and barcode tools the model can call on device. Dynamic Profiles. | https://developer.apple.com/ios/whats-new |
| Apple Foundation Models on Private Cloud Compute, free tier | "No cloud API cost" for apps in the App Store Small Business Program with fewer than 2 million total first-time downloads. | https://developer.apple.com/wwdc26/guides/apple-intelligence/ . Rate limits and quotas not found. |
| Evaluations framework, `fm` CLI, Python SDK | Testing and scripting for AI features. | Same page. |
| Core AI | New framework to load and run your own models on device (ahead-of-time compilation, memory control). | https://developer.apple.com/wwdc26/guides/ios/ |
| App Intents for Siri AI | Entity schemas (app content goes into Spotlight's semantic index), intent schemas (no fixed phrases), View Annotations API (on-screen awareness), App Intents Testing framework. Schema domains named: task management, photo editing, communication. | https://developer.apple.com/wwdc26/guides/apple-intelligence/ |
| Siri AI Developer Preview | Custom actions as Siri "tools" plus "app skills" for multi-step tasks, in the 27.3 betas. Works only for Xcode builds and internal TestFlight. Customers get it "in a few months"; App Store submission opens "in the spring" (2027). API may change. | https://developer.apple.com/news/?id=gdk2umrf , https://developer.apple.com/documentation/appintents/siri-ai-developer-preview |
| PencilKit handwriting recognition | `PKStrokeRecognizer`, 29 languages, fully on device, model ships with the OS. Also stable stroke IDs, stroke slicing, Bézier conversion. Apple calls it "one of the most requested capabilities for PencilKit". Available on iOS, iPadOS, macOS and visionOS 27. | https://developer.apple.com/videos/play/wwdc2026/203 |
| PaperKit | Paper-like writing surface (introduced in iOS 26, extended in 27). | https://developer.apple.com/ipados/whats-new/ |
| Music Understanding framework | On-device analysis of key, rhythm, structure, pace, instrument activity and loudness, from a file or a live buffer stream. Final Cut Pro uses it for beat grids and montage. | https://developer.apple.com/videos/play/wwdc2026/253 |
| NowPlaying framework | Playback on Lock Screen, Control Center, Dynamic Island, CarPlay. | iOS guide. |
| CarPlay | Video apps (parked only, supported cars only), Voice Control template for all app categories, new list/thumbnail/details templates, navigation panels. The session states CarPlay "supports Live Activities and widgets from any app". | https://developer.apple.com/videos/play/wwdc2026/212 |
| WidgetKit | Widgets customised through App Intents and dynamic styling. | iOS guide. |
| SwiftUI | Document-based apps with direct disk access, reordering across lists and grids, lazy prefetching. | iOS guide. |
| UIKit layouts for iPhone Mirroring | Apps can adapt when mirrored. | iOS and iPadOS guides. |
| Generated subtitles | Automatic in the system player; no API to adopt. English first. | https://developer.apple.com/videos/play/wwdc2026/256 |
| Image Playground API | New generative model on Private Cloud Compute, any style. | Apple Intelligence guide. |
| Visual intelligence | Best-practice session for app content search and one-tap actions. | Apple Intelligence guide. |

End-user features in iOS 27.0–27.3 that matter because they absorb third-party categories (verified, https://support.apple.com/en-us/149076, published 14 December 2026):

- Siri AI with personal context, on-screen awareness, app actions; a Siri app; **Siri mode in Camera** ("splitting a bill or checking a meal's nutrition", adding a custom pass to Wallet).
- Write with Siri and system-wide proofreading.
- Safari: Organize by Topic, **Notify Me** for page changes such as price drops, Describe an Extension; Vertical Tabs in 27.3.
- Shortcuts: **Describe a Shortcut**.
- Redesigned Screen Time with time allowances and schedules; new child-account setup where parents choose apps.
- 27.3: **Health app redesign** (Insights, For You, Longevity, Health Age, camera-based movement assessment, lab booking). Siri acts on up to 1,000 items per request. StandBy faces.
- iPadOS 27: faster window closing, switching and dragging; external USB copy up to 5x faster (Apple newsroom, 14 September 2026, https://www.apple.com/newsroom/2026/09/major-updates-for-apples-software-platforms-are-now-available/).
- Siri AI needs iPhone 15 Pro or iPhone 16 and later. Per Apple's newsroom it launched in English, was not initially available in the EU on iPhone/iPad, and not in China.

Reported, not verified on Apple pages:

- **iPhone Duo** (Apple's foldable): on sale 23 October 2026 from $1,999 (Notebookcheck, https://www.notebookcheck.net/Apple-iPhone-Duo-Developers-can-now-submit-optimized-apps.1418401.0.html). Apps can respond to hinge position and fold angle; older-SDK apps sit in a centred window; iOS 27.1 SDK needed for full fill (sources disagree on 27.0 vs 27.1). Apple's update notes do confirm the device exists (27.3 lists iPhone Duo features).
- Apple's counts of "optimized" Duo apps: about 100,000 on 6 November, 400,000 in early December (MacDailyNews, https://macdailynews.com/2026/12/04/apples-iphone-duo-surpasses-400000-optimized-apps-just-six-weeks-after-launch/), 500,000 on 14 December (single source). Critics say any app built with the newer SDK counts. Gmail, Chrome, Teams, LinkedIn, Amazon, Reddit, Uber, WhatsApp and Telegram were reported as still lacking full layouts.
- Notebookcheck reports an **April 2027 deadline for Duo screenshots** on submitted apps. Unverified against App Store Connect documentation.
- macOS 27 Sidecar accepts finger touch (Apple silicon Mac, iPadOS 27). Apple technote TN3212 exists on adopting gesture recognizers for it (https://developer.apple.com/documentation/technotes/tn3212-adopting-gesture-recognizers-for-sidecar-touch-support). Apps do not inherit touch automatically.
- iPhone Mirroring window is resizable in macOS 27 and can show an app's iPad layout; not supported on iPhone 11, 12, 13 or SE.
- iPadOS 27 still has no clipboard history, terminal or Xcode (AppleInsider beta review, 19 June 2026; MacStories review).

### 1b. iOS/iPadOS 26 (September 2025)

| Capability | Status | Source |
|---|---|---|
| AlarmKit: real alarms and timers that break through Silent and Focus, full-screen, Lock Screen and Dynamic Island, custom button actions | Verified | https://developer.apple.com/videos/play/wwdc2025/230/ |
| SpeechAnalyzer / SpeechTranscriber: on-device speech-to-text replacing SFSpeechRecognizer, model ships with OS | Verified session exists | https://developer.apple.com/videos/play/wwdc2025/277/ |
| HealthKit Medications API: read medications and dose events; sample app also logs doses and side effects. A forum post says no changes in iOS 27. | Verified session; write rules not confirmed | https://developer.apple.com/videos/play/wwdc2025/321/ , https://developer.apple.com/forums/thread/833045 |
| Visual intelligence search via App Intents | Verified docs exist; examples reported are Google, Etsy, Pinterest | https://developer.apple.com/documentation/visualintelligence |
| BGContinuedProcessingTask: user-started work continues in background with a Live Activity. Developer forums report device-specific failures, slower background ML, and GPU access apparently iPad-only. | Verified API; problems are forum reports | https://developer.apple.com/forums/thread/816774 , https://developer.apple.com/forums/thread/807957 |
| iPadOS 26 windowing, menu bar, Preview, Phone, Journal on iPad; Slide Over returned in 26.1 (one app only) | Reported | MacRumors, 3 November 2025 |
| Local capture on iPad: system toggle in Control Center, not an API | Reported | MacStories review; Apple podcasters page https://podcasters.apple.com/support/5589-local-capture-ipad-high-quality-audio-video |
| CarPlay widgets (any iPhone widget) and Live Activities (support the small activity family); voice-based conversational app category from iOS 26.4 | Verified in CarPlay session/guide | https://developer.apple.com/download/files/CarPlay-Developer-Guide.pdf |
| Live Activities on Mac: mirrored from iPhone into the menu bar, no developer work, opens iPhone Mirroring. One reviewer said timers did not appear. | Reported | 9to5Mac, 16 June 2025 |
| Scheduled Live Activities for third-party apps | Reported | 9to5Mac, 4 December 2025 |
| Call Translation: developers found only an on/off action (`CXSetTranslatingCallAction`) for VoIP apps | Forum report | https://developer.apple.com/forums/thread/789314 |
| Call Screening: system feature, no third-party API found; CallKit blockers regressed in the beta | Forum report | https://developer.apple.com/forums/thread/794740 |
| Wi-Fi Aware: peer-to-peer without internet; iPhone-to-Android pairing failures reported | Forum report | https://developer.apple.com/forums/thread/790195 |
| EU-only: third-party default phone and carrier-messaging apps | Reported | MacRumors, 8 July 2025 |
| NFC and Secure Element platform: needs a commercial agreement, entitlement and fees; territory list varies | Verified page exists | https://developer.apple.com/support/nfc-se-platform |
| Declared Age Range API | Verified | https://developer.apple.com/ios/whats-new (2025 version via search) |

### 1c. Distribution and payment rules (all reported; verify before acting)

- **US**: link-outs to web checkout are described as commission-free under the April 2025 contempt order. The Ninth Circuit said Apple may charge some cost-based commission. Apple asked the district court on 13 August 2026 for 15% standard, 10% for renewals and partner programs, 5% for Small Business Program apps. The Supreme Court granted review on 30 June 2026; one source gives 11 January 2027 for argument. Sources: https://indietooling.com/posts/apple-link-out-supreme-court , https://www.supremecourt.gov/DocketPDF/25/25-1311/424150/20260914154510009_2026-09-14%20No.%2025-1311%20Apple-Epic%20Merits%20Opening%20Brief.pdf
- **EU**: sources describe unified terms from 1 October 2026 with a 5% Core Technology Commission replacing the per-install fee, and link-out commissions of roughly 10–15%. Sources conflict on exact rates (https://blog.funnelfox.com/apple-app-store-fees-2026-eu-dma/).
- **Japan**: changed terms since December 2025; figures conflict.
- Inference: a US web checkout is worth building into the paywall plan now, but margins should be modelled at 5–15% in case the court sets a rate in 2027.

---

## 2. Indie apps that won by adopting something new early

| App | What it adopted | Evidence | Quality of evidence |
|---|---|---|---|
| Erly (push-up alarm), solo founder | AlarmKit (iOS 26). Alarm feature shipped about 19 days after the MVP. | $50K+ in a 28-day period in early 2026, 200,000+ downloads; $30K in month three. https://yespress.io/early-push-up-alarm-app-50000-month | Founder-reported via interview and blogs. Launch date unclear ("end of 2025"). |
| Alarmify (music alarm) | AlarmKit credited for late-2025 growth | Flippa listing: 2M lifetime downloads, about $41.8K monthly profit. https://flippa.com/12753877-7-year-ios-music-alarm-for-spotify-apple-music-exploding-with-apple-s-new-alarmkit-framework-includes-all-streaming-revenue-from-users-sleep-playlists | Seller's claim. |
| Awake (by the maker of Structured) | AlarmKit missions, Live Activity snooze | Launched September 2025, covered by TechCrunch (15 September 2025) and MacStories. | No revenue data. |
| Hearing Buddy (Krager Labs) | On-device live captions; switched from WhisperKit to the iOS 26 Speech framework; requires iOS 26 | Apple Design Award finalist (Inclusivity), June 2026; App Store Awards Cultural Impact winner, 3 December 2026. Listing showed about 26 ratings. https://www.apple.com/newsroom/2026/12/apple-reveals-the-winners-of-the-2026-app-store-awards/ , https://devpost.com/software/hearing-buddy | Awards verified. No revenue data. Shows Apple will honour a very small app. |
| Detail (video editor) and Essayist | Both in Apple's September 2025 Foundation Models showcase | Then won iPad App of the Year and Mac App of the Year 2025. https://www.apple.com/newsroom/2025/09/apples-foundation-models-framework-unlocks-new-intelligent-app-experiences/ | Verified facts; the link between the two is my inference. |
| Stoic, Stuff, CellWalk, Streaks, SmartGym and 16 others | Foundation Models at launch | Named in the same Apple newsroom piece. | Verified. No revenue data found for any Foundation Models app. |
| (Not Boring) Camera | Siri AI actions (capture, switch cameras, timers) | iPhone App of the Year 2026; Apple's write-up cites the Siri integration. | Verified. |
| Mockup (Apprime Studio) | "Expanded Siri integration" on iPad | iPad App of the Year 2026. | Verified. |
| Moonlitt, Tide Guide | Liquid Glass | Apple Design Award winners 2026 (Interaction; Visuals and Graphics), praised for Liquid Glass. https://www.apple.com/newsroom/2026/06/apple-reveals-winners-of-the-2026-apple-design-awards/ | Verified. |
| Guitar Wiz (Bijoy Thangaraj) | Accessibility APIs | Apple Design Award, Inclusivity, 2026. | Verified. |
| Magic Lasso Adblock | Shipped Liquid Glass days after iOS 26 | Developer says growth rose over 1,000% in 24 hours, partly due to a Safari extension prompt. Indie Hackers post. | Self-reported, confounded. |
| Tiimo | iPhone App of the Year 2025 | Downloads about 68x baseline, ARR +66% in two months; finalist stage alone gave about 12x. Award users converted worse. https://www.revenuecat.com/blog/growth/tiimo-app-of-the-year | RevenueCat case study via snippet. Shows the size of the award effect. |
| Bevel | Health data insights on Watch | $10M Series A (October 2025); Apple Watch App of the Year 2026. | Verified award. Not indie-scale. |
| Cal AI | Photo calorie counting | 15M downloads, $30M+ annual revenue; bought by MyFitnessPal, announced 2 March 2026 (TechCrunch). | Reported. |

Other 2026 award facts (verified): Mac App of the Year is Things 3; Apple TV is Letterboxd; Vision Pro is Museas; Cultural Impact also went to Unedo, setlog, and Roger, Consume Me and Tiny Bookshop. 2026 App Store Award finalists included ElevenReader, Raylie, Moonlitt and StressWatch (reported).

Market backdrop (reported):

- RevenueCat State of Subscription Apps 2026: new subscription app launches about 14,700 a month in January 2026 against about 2,000 in January 2022. Share of new apps passing $1,000 a month fell from 19% (2024 launches) to 17% (2025). Top quartile grew MRR 80%, bottom quartile fell 33%. Photo and Video had the highest share crossing $1K a month (21.4%). AI apps earn about 41% more per user but churn about 30% faster. https://www.revenuecat.com/state-of-subscription-apps-2026/ , https://ppc.land/ai-apps-earn-41-more-per-user-but-churn-30-faster-revenuecat-finds/
- Appfigures: app releases up 60% year over year in Q1 2026; downloads fell for a fifth year in 2025 while non-game spending rose 33.9% to $82.6B (TechCrunch, 14 January and 18 April 2026).
- Inference: the pattern in the table is "one narrow job, built on a brand-new system capability, shipped in the first months". Apple's editorial attention follows new-API adoption, and the award effect is large.

---

## 3. What users ask for and do not get

Reddit evidence is missing (see limits). What I found elsewhere:

- **Clipboard history on iPad and iPhone.** MacStories' iPadOS 27 review asks for a clipboard manager; AppleInsider's beta review (19 June 2026) says users are "still waiting on features like clipboard history and system-wide extensions". iOS 27 only added a paste suggestion (MacRumors, 1 July 2026). Platform limits make a true third-party manager impractical.
- **Terminal and Xcode on iPad.** MacRumors wishlist thread; "The iPad Pro Can Run a Language Model Now, It Still Won't Open a Terminal" (https://www.jordanrobison.net/p/the-ipad-pro-can-run-a-language-model). Not something a third party can supply.
- **Audio routing on iPad.** MacStories: apps like Audio Hijack "still cannot exist on the iPad".
- **A floating notepad on iPad.** MacRumors thread "With iPadOS 27, I would like to see…" (https://forums.macrumors.com/threads/with-ipados-27-i-would-like-to-see.2477871/): a poster wants to slide a small notepad over the current app to jot a thought.
- **StandBy on iPad.** Apple Support Communities, March 2025, "STANDBY MODE for iPad?!? Please" (https://discussions.apple.com/thread/256012868). iOS 27.3 extends StandBy on iPhones only.
- **Simpler iPad multitasking and a real external-display desktop.** MacRumors threads; MacStories notes no clamshell mode and Home Screen only on the iPad's own display.
- **Screen recording with tap pointers and editing.** Apple Support Communities thread "iPhone screen recording app recommendations with tap pointer and editing options" (https://discussions.apple.com/thread/255995562).
- **System audio / screen recording permissions for third-party apps** on iOS (MacRumors iOS 27 wishlist thread).
- **Full-screen apps on iPhone Duo.** Multiple guides on "apps not using the full screen"; there is no user setting to force it.
- **A working iPhone-to-Android nearby transfer** (developers asking for a Wi-Fi Aware demo on Apple's forums).
- **Handwriting recognition in third-party apps**: Apple itself says it was among the most requested PencilKit capabilities.
- **In-app control of call translation** for VoIP apps (Apple Developer Forums, unanswered).

iPad pro-app picture: Final Cut Pro, Logic Pro and Pixelmator Pro are now on iPad through Apple Creator Studio (announced January 2026, $12.99 a month), but Apple's June 2026 notes list several Final Cut features as Mac-only (Auto Mask, Advanced Trimming). Apple's iPad App of the Year was a creation tool in both 2025 (Detail) and 2026 (Mockup).

---

## 4. Categories to avoid

| Category | Evidence |
|---|---|
| AI chat wrappers | Siri AI is built in with its own app; Foundation Models lets any app call Claude or Gemini; RevenueCat finds AI apps churn about 30% faster. |
| Photo calorie counters | Cal AI ($30M+ a year) now belongs to MyFitnessPal, and iOS 27's Siri mode in Camera checks a meal's nutrition (Apple support page). |
| Habit trackers | Hundreds on the store; incumbents such as HabitKit report about $28K MRR (January 2026, self-reported) after years of compounding. |
| AI meeting note-takers | Over $1B of venture funding; Fathom, Otter, Fireflies, Read AI and Granola all have free tiers (October 2026). |
| "Mission" wake-up alarms | Alarmy is estimated at $500K–$1M a month; Erly, Awake, AlarmK, Gem Alarm and others arrived within a year of AlarmKit. |
| Medication reminder alarms | One search returned seven new iOS 26 pill-alarm apps (PillChime, MedBox, MedMinder, On Dose, Pill Reminder Kit and others). |
| Health and recovery dashboards | Bevel raised $10M and won Watch App of the Year; iOS 27.3 rebuilt the Health app with Insights and Health Age. |
| Price-drop and page-change trackers | Safari's Notify Me in iOS 27. |
| Bill splitters, Wallet pass makers | Siri mode in Camera splits bills and adds custom passes. |
| Shortcut generators, grammar keyboards | Describe a Shortcut; system-wide proofreading and Write with Siri. |
| Spam call blockers, parcel and flight trackers | iOS 26 Call Screening and Wallet tracking (reported as "Sherlocked" in 2025 coverage). |
| Screen-time blockers | Opal charges $99.99 a year and iOS 27 redesigned Screen Time with allowances and schedules. Evidence of crowding here is thinner than for the rows above. |
| Dating, flashlights, sound effects, wallpapers, simple timers, fortune-telling | Reported as named in Apple's rewritten guideline 4.3(b) on 8 June 2026 as saturated; new entries must be "meaningfully different". Not checked against the guideline text. |
| Generic iOS screen recorders | Many near-identical listings (Kliptra, Creavit Studio, Srecorder, Recordrr, Demo Scope, iRecordScreen). |
| iPad clipboard managers, terminals, audio routers | Strong demand, but the platform blocks a real implementation. |
| VoIP call translation, EU default phone apps, NFC payments | Need telecom infrastructure or a commercial agreement with Apple. |

---

## 5. Opportunities

Each entry: need, enabling capability and minimum OS or hardware, demand evidence, existing apps and their weakness, ease of cloning. Product suggestions inside each entry are my inference.

### O1. Handwriting-to-structure apps for iPad
- **Need**: write by hand and get typed, structured data: field and inspection logs, lab notebooks, kids' maths and spelling practice with auto-marking, script practice for language learners, handwritten planners that become calendar entries.
- **Enabled by**: `PKStrokeRecognizer` (iPadOS/iOS 27, 29 languages, on device), PaperKit, stable stroke IDs. Any iPad with Pencil support on iPadOS 27.
- **Demand**: Apple says it was among the most requested PencilKit capabilities (WWDC26 session 203, June 2026).
- **Existing**: Goodnotes and Notability are broad notebooks; MyScript-based apps use a licensed engine. I found no third-party adopter of the new API yet.
- **Cloning**: moderate. The recogniser is free to everyone, so the defence is a vertical (templates, export formats, marking logic).

### O2. A Siri-AI-first utility, ready for the spring 2027 opening
- **Need**: people will expect to ask Siri for things inside third-party apps. Apps with clean entities and tool intents get used without being opened.
- **Enabled by**: App Intents tools, app skills, entity schemas, View Annotations. iOS 27.3 or later; iPhone 15 Pro, iPhone 16 or later. Customer availability "in a few months", App Store submissions "in the spring".
- **Demand**: both 2026 Apps of the Year (iPhone and iPad) were cited by Apple for Siri integration. Demand from users is not yet measurable.
- **Existing**: only system schema domains work for customers today. Launch partners are not public.
- **Cloning**: the API work is easy. The window is timing plus a data model Siri cannot already reach through Mail, Notes and Photos (for example home inventory and warranties, vehicle or pet records, collections).
- **Risks**: API may change during preview; Siri AI was not initially offered in the EU or China.

### O3. Apps built for the iPhone Duo's postures
- **Need**: apps that use the half-open "tabletop" pose and the two panes, not just a wider layout.
- **Enabled by**: fold state and angle APIs, iOS 27.1 SDK. iPhone Duo only ($1,999).
- **Demand**: press roundups keep returning to the same handful of apps (Tiny Computers, Delta, Toastie, MD Vinyl, Twofold); guides on apps not filling the screen; major apps still lagging in December 2026. Apple has not released Duo sales.
- **Existing**: 500,000 "optimized" apps by Apple's count, but the bar is an SDK rebuild.
- **Ideas**: face-to-face tools where each person gets a screen half (conversation translator, two-player utilities), desk-clock and dashboard modes, camera and teleprompter tools that use the cover display as a preview.
- **Cloning**: moderate. Small installed base, high-spending owners, strong chance of editorial featuring.

### O4. App-demo capture on iPhone and iPad with a Mac finishing studio
- **Need**: developers and creators want polished device recordings with visible taps, zooms and framing, and now need new screenshots and previews for the Duo.
- **Enabled by**: ReplayKit broadcast on device; resizable iPhone Mirroring in macOS 27 (iOS 27; not iPhone 11–13 or SE) which lets a Mac app capture the mirrored phone with the pointer standing in for touches; reported April 2027 Duo screenshot deadline.
- **Demand**: Apple Support Communities thread asking for tap pointers and editing; a wave of new iOS recorders with "smart zoom" in 2025–26.
- **Existing**: Kliptra, Creavit Studio, Demo Scope, Srecorder, Recordrr. They are phone-only, mostly subscription with watermarks, and I believe a broadcast extension cannot see touch locations system-wide (my understanding, not verified this session).
- **Cloning**: the phone half is easy and crowded. A Mac + iPhone + iPad workflow is much harder to copy and suits a Mac publisher.

### O5. Desktop-class iPad editions of Mac utilities with long-running jobs
- **Need**: batch media conversion and compression, long exports, file processing on iPad that keeps running when you switch apps, working with external drives.
- **Enabled by**: `BGContinuedProcessingTask` (iPadOS 26; background GPU appears to be iPad-only), iPadOS 26 menu bar and windowing, 5x faster external copies in iPadOS 27, SwiftUI document apps with direct disk access.
- **Demand**: 9to5Mac called it a "Mac-like power that pro users will love" (1 October 2025); Apple's iPad App of the Year went to creation tools two years running.
- **Existing**: few polished batch tools on iPad. Developer forums report reliability problems with the background API, so testing cost is real.
- **Cloning**: moderate. A Mac publisher with SwiftUI code has a head start.

### O6. Live captions and transcription for a specific audience
- **Need**: private, offline captions for people and settings that general tools ignore: classrooms and lectures (with Pencil notes on iPad), group conversations, places of worship, clinics.
- **Enabled by**: SpeechAnalyzer (iOS 26), no model download.
- **Demand**: Hearing Buddy's two Apple honours in 2026.
- **Existing**: Hearing Buddy (hard-of-hearing); meeting note-takers are saturated and cloud-based.
- **Cloning**: easy technically. Pick an audience and its workflow.

### O7. CarPlay glanceables for a driver segment
- **Need**: useful information on the car screen without a CarPlay app: parking timers, trip progress for families, EV charging state, gig-driver shift earnings and mileage.
- **Enabled by**: widgets on CarPlay (iOS 26) and Live Activities (small family); Voice Control template for every category (iOS 27). No CarPlay entitlement needed for widgets and Live Activities.
- **Demand**: MacStories found some widgets do nothing in the car; BGR says many are not useful on the road (2025).
- **Existing**: almost no widgets designed for the car.
- **Cloning**: easy to moderate.

### O8. Music practice and beat tools
- **Need**: find the key, beat grid and sections of any track for practice loops, count-ins, dance and fitness timing, or beat-matched short videos.
- **Enabled by**: Music Understanding framework (iOS 27), on device, file or live.
- **Demand**: not measured. Guitar Wiz's 2026 Apple Design Award shows indie music-education apps get noticed. Photo and Video has the best hit rate for new subscription apps.
- **Existing**: no third-party adopters found. Final Cut Pro uses it internally.
- **Cloning**: moderate; interface quality decides it.

### O9. Zero-inference-cost document explainer
- **Need**: photograph an official letter, bill, contract or manual and get a plain explanation and next steps, privately. Useful for people reading in a second language and for older users.
- **Enabled by**: multimodal Foundation Models with on-device OCR tools; free Private Cloud Compute for Small Business Program apps under 2M downloads. Apple Intelligence devices.
- **Demand**: not measured directly. Signeasy shipped document summaries in Apple's 2025 showcase.
- **Existing**: cloud AI wrappers that pay per token and charge weekly subscriptions. A small developer can charge once.
- **Cloning**: easy. Siri's camera mode overlaps. The edge is price and specialisation.

### O10. Schedule-aware alarms
- **Need**: alarms tied to a rotating shift pattern, the first calendar event, or travel time, not a fixed clock time.
- **Enabled by**: AlarmKit (iOS 26).
- **Demand**: the alarm category is the clearest proven money in this research (Erly, Alarmify).
- **Existing**: mission alarms and pill alarms are crowded; AnyDayAlarm covers far-future dates. I did not find a strong shift-work or calendar-driven alarm, but did not search exhaustively.
- **Cloning**: very easy. Needs a niche and a distribution plan.

### O11. Companion on top of Apple Health medications
- Need: adherence reports for clinicians, side-effect journals, caregiver views, without re-entering the medication list. Enabled by the HealthKit Medications API (iOS 26). Existing pill apps keep their own lists. Risk: the 27.3 Health redesign. Cloning: easy to moderate.

### O12. Visual intelligence for collectors
- Need: point the camera at an item and see whether you own it, add it, or look up its value. Enabled by visual intelligence search through App Intents (iOS 26, Apple Intelligence iPhones). Only large shopping and search apps are reported as adopters. Cloning: moderate, needs a catalogue.

### O13. iPad desk dashboard
- Need: StandBy-like always-on display for iPad. Demand: Apple Support Communities requests; iOS 27.3 StandBy stays iPhone-only. Enabled by widgets and Live Activities on iPad. Cloning: very easy; I did not survey existing clones.

### O14. Slide Over scratchpad with Mac and iPhone sync
- Need: a tiny note surface over the current iPad app (MacRumors request). Enabled by Slide Over (iPadOS 26.1, one app at a time) plus handwriting recognition. Cloning: easy; value comes from a Mac menu bar counterpart.

### O15. Mac job status on iPhone, Watch and car
- Need: see a long Mac export, render or recording on the phone. Enabled by Live Activities (which also mirror to the Mac menu bar and CarPlay). A feature for existing Mac apps more than a product.

### O16. iPad as a touch control surface for a Mac app
- Need: timeline scrubbing, palettes and controls on the iPad while the Mac does the work. Enabled by Sidecar touch (macOS 27, Apple silicon) or a native companion. Blender has reportedly added Sidecar touch support.

### O17. iPhone app that behaves well in iPhone Mirroring
- Need: iPhone-only apps used from the Mac in a resizable window. Enabled by UIKit layouts for iPhone Mirroring (iOS 27). Low cost if an iPad layout already exists.

### O18. Family and child-account apps
- Need: quality paid apps for children as iOS 27 lets parents pick apps during child-account setup. How apps are surfaced there is unverified. Low confidence.

### O19. Nearby transfer to Android over Wi-Fi Aware
- Demand is broad, but pairing failures are reported and it needs an Android app too. Not recommended now.

### O20. Call translation or EU default phone apps
- Infrastructure-heavy and API-limited. Not recommended.

### Ranked top 10

1. O1 Handwriting-to-structure on iPad
2. O2 Siri-AI-first utility for spring 2027
3. O3 iPhone Duo posture apps
4. O4 Device demo capture with a Mac studio
5. O5 Desktop-class iPad editions with background jobs
6. O6 Audience-specific live captions
7. O7 CarPlay glanceables
8. O8 Music practice and beat tools
9. O9 Zero-inference-cost document explainer
10. O10 Schedule-aware alarms

Ranking logic (inference): how new the capability is, how few adopters I could find, how well it fits a team that already ships Mac apps, and how hard it is to copy. O10 has the best revenue evidence and the weakest defence, so it sits last. O2 and O3 have the weakest demand data and the best timing.

---

## 6. Mac + iPhone + iPad combinations

- **Capture on device, finish on Mac** (O4). Resizable iPhone Mirroring and the Duo asset deadline make this timely.
- **Handwrite on iPad, structured result on Mac** (O1, O14). `PKStrokeRecognizer` also exists on macOS 27, so recognition can run on either side.
- **Start on Mac, watch on iPhone** (O15). Live Activities now reach the Mac menu bar, CarPlay and the Watch Smart Stack.
- **iPad as control surface** (O16).
- **One purchase, three layouts**: iPhone app, iPad layout, and the iPad layout shown through iPhone Mirroring on the Mac (O17).
- **One Siri vocabulary across devices**: the Siri app syncs conversations across iPhone, iPad, Mac, Watch and Vision Pro (Apple newsroom, 14 September 2026), so entities defined once are reachable everywhere (O2).

---

## 7. Open questions worth checking next

- Reddit and HN demand threads, once those hosts are reachable.
- Whether the April 2027 Duo screenshot requirement is in App Store Connect documentation.
- Quotas on the free Private Cloud Compute tier.
- Whether iOS broadcast extensions can obtain touch locations (affects O4).
- Whether any app already ships `PKStrokeRecognizer` or Music Understanding features.
- The district court's link-out rate decision and the Supreme Court argument in January 2027.
- iPhone Duo sales, once Apple or analysts publish them.
