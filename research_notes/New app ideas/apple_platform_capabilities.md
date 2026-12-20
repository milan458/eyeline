# Apple platform capabilities: what is new, what is under-used (as of 20 Dec 2026)

Research question: which new or recent Apple developer capabilities make new kinds of third-party apps possible on Mac, iPhone and iPad, and which are still under-used.

## How to read this file

Confidence labels used throughout:

- **[Apple]** read directly on developer.apple.com, apple.com/newsroom or support.apple.com in this session.
- **[Press]** from search-result summaries of press or blogs. I could not open the articles: the network proxy here only resolves Apple hosts (macrumors.com, mjtsai.com, tidbits.com, cupertinolens.com and swiftchronicle.com all failed to resolve). Treat details as reported, not read.
- **[Prior]** from general knowledge of the WWDC 2025 cycle, not re-checked this session.
- **[Unverified]** a single weak source, or sources disagree.

"Under-used" ratings are my judgement, not measured data. Nobody publishes adoption counts for these APIs.

Dates: WWDC26 keynote 8 Jun 2026. iOS 27 / macOS 27 "Golden Gate" released 14 Sep 2026 (one Japanese report says 15 Sep). 27.2 on 26 Oct 2026. 27.3 on 14 Dec 2026. 27.4 beta announced 15 Dec 2026.

---

## 1. The 2026 cycle (macOS 27 Golden Gate, iOS 27, iPadOS 27, through 27.3)

### 1.1 Headline facts

| Fact | Detail | Source |
|---|---|---|
| Names | macOS 27 "Golden Gate", iOS 27, iPadOS 27, Xcode 27, Swift 6.4 | [Apple] newsroom, release notes |
| Intel | macOS 27 runs on Apple silicon only. Xcode 27 is Apple silicon only. Rosetta is not reinstalled on upgrade; macOS 28 drops Intel software "except legacy games". Settings lists Intel apps that will stop working | [Apple] macOS 27 release notes |
| New hardware | iPhone Duo (foldable; customers 23 Oct 2026; Duo screenshots mandatory from April 2027). MacBook Pro with Touch (announced 28 Oct, on sale 6 Nov 2026 per press, from $2,899). MacBook Neo (A18 Pro) is on Apple's Apple Intelligence device list | [Apple] dev news; [Press] for price and dates |
| Apple Intelligence devices | iPhone 15 Pro and later, iPad mini (A17 Pro), iPads and Macs with M1 or later, MacBook Neo, Vision Pro | [Apple] newsroom |
| Siri AI | New Siri built with Google Gemini models; Siri app with history; in Spotlight "Search or Ask" on Mac. English at launch; 27.2 added French, Japanese, Korean, Portuguese, Spanish; 27.3 added more. Not in mainland China. Not in the EU on iOS/iPadOS/watchOS (available on Mac and Vision Pro in the EU). Not for under-13s. Daily usage limits; "expanded access will be available for a fee in the future" | [Apple] newsroom, dev news 3 Nov |

### 1.2 New and changed developer capabilities

Each entry: what it does; platforms and minimum OS; limits; who uses it; how under-used.

**Siri AI for third-party apps (App Intents: tool intents, generable entities, app skills, card snippets)**
- What: `@AppIntent(.tool)` makes an intent callable by Siri as a tool; `@AppEntity(.generable)` lets Siri create and fill an entity; "app skills" teach Siri a multi-step task; `CardSnippet` shows branded results; `IntentAuthenticationPolicy` gates sensitive content. Siri can act without the app being named when the app is frontmost, has a Live Activity, or is already in the conversation, and can chain across apps.
- Platforms: iOS, iPadOS, macOS, visionOS 27.3+. Apple Intelligence device and supported region and language required.
- Limits: this is a **Developer Preview**. It only works for Xcode development builds and *internal* TestFlight testers. For App Store and external TestFlight builds the system ignores the API. Apple's timeline: integrations reach customers "in a few months", App Store submission opens "in spring" (2027). API may change. No special entitlement, per press.
- Already shipping to users today: only the system schema domains (Audio, Calendar, Camera, Clock, Mail, Maps, Messages, Notes, Phone, Photos, Reminders, System and in-app search, Video; plus Shortcuts-only domains Books, Browser, Files, Journaling, Presentation, Reader, Spreadsheet, Whiteboard, Word processor).
- Also new in June 2026: `LongRunningIntent`, `UndoableIntent`, `CancellableIntent`, `EntityCollection`, `SyncableEntity`, `IndexedEntityQuery`, `RunSystemShortcutIntent` (interactive widgets can run shortcuts or system actions), View Annotations API (maps on-screen views to entities), App Intents Testing framework, Siri Evaluations framework (27.3), Siri Integration Advisor in Xcode.
- Under-use: **very high, by construction**. No App Store app can ship custom Siri AI actions yet. Whoever has tool intents and skills ready on day one of the spring 2027 opening gets the launch window.
- Sources: https://developer.apple.com/documentation/appintents/siri-ai-developer-preview , https://developer.apple.com/news/?id=gdk2umrf , https://developer.apple.com/documentation/updates/appintents [Apple]

**Foundation Models framework, 2026 version**
- What: one Swift API over (a) the on-device system model, (b) `PrivateCloudComputeLanguageModel`, Apple's larger server model with bigger context and stronger reasoning, (c) any third-party model through the `LanguageModel` protocol (Apple names Claude and Gemini), (d) your own models via `CoreAILanguageModel` or `MLXLanguageModel`. Adds image input, built-in `OCRTool` and `BarcodeReaderTool`, Dynamic Profiles (swap model, tools and instructions mid-session), `ToolCallingMode`, an Instruments template, `fm` CLI and a Python SDK.
- Platforms: framework is iOS, iPadOS, macOS, visionOS 26.0+, watchOS 27.0+. The 2026 additions need the 27 releases. On-device model context was 4,096 tokens as of Feb 2026.
- Limits: Apple Intelligence devices only, feature must be enabled, supported language and region. PCC is free of cloud API cost only for App Store Small Business Program members with fewer than 2 million total first-time downloads. Apple publishes no paid PCC price. A blog says developers who outgrow the limit get six months to migrate [Unverified].
- Users: Apple named SmartGym, Stoic, SwingVision, Stuff, OmniFocus 4, VLLO, CellWalk, Streaks, Agenda in Sept 2025 [Press, Apple newsroom]. No list found for PCC or multimodal use.
- Under-use: on-device text is moderately adopted, mostly as small "smart" touches. **Free PCC plus image input is new and I found no shipping examples**. For an indie this removes the inference bill, which was the main reason small apps avoided LLM features.
- Sources: https://developer.apple.com/documentation/updates/foundationmodels , https://developer.apple.com/macos/whats-new/ , https://www.apple.com/newsroom/2026/06/apple-aids-app-development-with-new-intelligence-frameworks-and-advanced-tools/ [Apple]

**Core AI (new framework)**
- What: load, specialize and run your own models on device, from small vision models to full LLMs; ahead-of-time compilation, stateful execution, memory controls. Models exposed through Core AI can be driven with Foundation Models code.
- Platforms: iOS, iPadOS, macOS, tvOS, visionOS, watchOS 27.0+. Apple silicon.
- Limits: background Neural Engine use needs entitlement `com.apple.developer.background-tasks.continued-processing.inference`. Press calls it the successor to Core ML; Apple has announced no Core ML removal date [Press].
- Under-use: high. Too new for visible adoption.
- Source: https://developer.apple.com/documentation/coreai , macOS 27 release notes [Apple]

**Evaluations framework**: Swift tests for model-driven features (datasets, criteria, synthetic data). iOS/iPadOS/macOS/visionOS/watchOS 27.0+. Developer tooling, not a product surface. [Apple]

**ScreenCaptureKit on iPhone and iPad (new in iOS 27)**
- What: ScreenCaptureKit, previously Mac-only, now runs on iOS, iPadOS, tvOS and visionOS 27.0. Apple's doc says it "replaces ReplayKit for screen streaming and mirroring. A broadcast extension is no longer necessary." Capture runs in the app process. `SCContentSharingPicker` offers full-display or current-app capture; `SCRecordingOutput` writes MP4 directly; `SCClipBufferingOutput` keeps a rolling 15-second buffer for instant clips; `SCVideoEffectOutput` gives a camera overlay (in-app capture only); microphone toggle in the picker; new `screen-capture` background mode keeps full-display capture alive in the background.
- Limits: needs `NSScreenCaptureUsageDescription`; user must pick content through the system picker. No camera overlay on full-display capture. Press and GitHub reports: API still labelled beta in some SDKs, simulator builds failed in early betas, one report that in-app capture freezes in background, one report that App Store Connect rejected the background mode value [Unverified].
- Users: SDK vendors moved first (LiveKit, Vonage pull requests) [Press, GitHub]. I found no consumer app marketing itself on this.
- Under-use: **high**. The old ReplayKit broadcast-extension design (50 MB memory cap, separate process) was the reason iOS screen-recording apps were poor. Clip buffering and direct recording make "instant replay", tutorial, bug-report and screen-plus-face recorders practical on iPhone and iPad.
- Sources: https://developer.apple.com/documentation/screencapturekit , https://developer.apple.com/documentation/screencapturekit/capturing-screen-content-on-ios [Apple]

**Live Activities native on Mac (ActivityKit on macOS 27.3)**
- What: Mac apps can start their own Live Activities, shown in the menu bar. (macOS 26 only mirrored iPhone activities.) Apple published a "Bring Live Activities to Mac" video with the Touch on Mac material.
- Platforms: ActivityKit lists macOS 27.3. Press says Apple silicon Macs; universal iPhone apps may need little code [Press].
- Under-use: **very high**, one week old. Natural fit for timers, renders, exports, uploads, builds, recordings, downloads, meeting countdowns.
- Sources: https://developer.apple.com/documentation/activitykit (platform metadata), https://developer.apple.com/touch-on-mac/ [Apple]

**Touch on Mac**
- What: MacBook Pro with a touch display. macOS turns touches into clicks so existing apps work; apps should adopt gesture recognizers for proper touch. New AppKit pieces in 27: `NSRefreshController` (pull to refresh), `NSTextSelectionManager`, gesture-exclusivity controls, `NSControl.Events`, Sidecar touch guidance (TN3212).
- Limits: one expensive model line so far. Xcode 27.3.
- Under-use: high but the installed base is tiny today. Worth designing for, not worth building a product around yet.
- Sources: https://developer.apple.com/news/?id=i9boeiqc , https://developer.apple.com/touch-on-mac/ [Apple]; hardware details [Press]

**iPhone Duo (foldable)**: recompile with Xcode 27.1; Device Hub previews poses and orientations; "optimized for iPhone Duo" badge on the product page; Duo screenshots required from April 2027. Under-use: high for apps that use the two-pane form well. https://developer.apple.com/news/?id=kkphp5qo [Apple]

**Visual Intelligence on Mac**: the Visual Intelligence framework (app content in visual search results) now lists macOS 27.0 as well as iOS/iPadOS 26.0. On Mac the user can have Siri act on a selected window (Shift-Command-Space). Under-use: high; I found no third-party adoption lists for either platform. [Apple]

**Spotlight semantic index and `SpotlightSearchTool`**: entity schemas feed Spotlight's semantic index so Siri can surface app content with attribution; from 27.3 Siri can surface any indexed entity, not only schema-conforming ones. `SpotlightSearchTool` lets a Foundation Models session search Core Spotlight (known token-limit bug with the on-device model without a focused configuration). Under-use: high. [Apple] macOS 27 and 27.3 release notes

**Suggested Actions framework**: messaging apps can show system-detected quick actions (add event, reminder, open in Maps) next to messages. iOS/iPadOS/macOS/visionOS 27.0+. Niche (messaging apps only). [Apple]

**Music Understanding framework**: on-device analysis of audio: rhythm, pace, loudness, key, instrument activity. All platforms 27.0+. No entitlement noted. Under-use: high. Enables DJ prep, practice tools, auto-edit-to-beat for video, workout music matching. [Apple]

**Now Playing framework, Media Intents, Media Device, AVSystemRouting**: new Swift Now Playing API; `AudioSearch` for Siri media requests; hardware vendors can ship a media device extension so any app can stream to their device (iOS/iPadOS 27.0). Mostly for media apps and hardware makers. [Apple]

**SwiftUI documents and UI**: `Document`, `ReadableDocument`, `WritableDocument` with direct disk access and progress (`FileDocument` deprecated); reorderable containers; `@State` is now a macro; selectable `Text` with system selection; `AsyncImage` HTTP caching. Removes much of the reason document apps stayed on AppKit. [Apple]

**WidgetKit**: widgets customizable through App Intents and dynamic styling; `RunSystemShortcutIntent` in interactive widgets. [Apple]

**StoreKit and App Store commerce**
- Multiseat subscriptions for organisations via Apple Business and Apple School Manager, from 22 Oct 2026 (on by default).
- Group Purchases for consumers and small teams, from 14 Dec 2026: one buyer pays for several seats and invites others; up to five volume discount tiers; StoreKit 2 multiseat APIs, Xcode 27.3.
- Subscription Bundles and Suites product types.
- Retention messages for subscriptions (4 Nov 2026).
- App Replacement (iOS/iPadOS 27.2+): migrate users to a successor app that takes over icon position and data; needs entitlement `com.apple.developer.superseded-application-identifiers`, by request.
- New product page assets (headers, search result assets).
- Under-use: Group Purchases is days old. It lets an indie sell "team" plans with no backend for seat management.
- Sources: https://developer.apple.com/news/scale-subscriptions-with-group-purchases , https://developer.apple.com/news/?id=yfo21auu , https://developer.apple.com/news/migrate-users-with-app-replacement [Apple]

**Virtualization, Accessory Access, DiskImageKit (macOS 27)**: USB accessory passthrough to VMs via the new Accessory Access framework; DiskImageKit creates and manages ASIF and raw disk images; vmnet port forwarding over loopback. Under-use: high but a developer-tools niche. [Apple]

**Spatial Preview (macOS 27 + visionOS 27)**, **USDKit**, **PaperKit**: Vision Pro oriented or content-tool oriented. Low priority for a small team without a Vision Pro audience. [Apple]

**Trust Insights** (iOS/iPadOS 27): system evaluation of whether a transaction looks coerced (social engineering). Needs an entitlement. For finance apps. [Apple]

**Health**: heart-rate and cycling-power workout zones; menopausal state types; users can grant limited-history access. [Apple]

**Other**: App Attest on macOS (DeviceCheck); CrashReportExtension; StateReporting + new Swift MetricKit; AudioAccessoryKit for third-party headphones (EU, later); PlayStation Access controller; Managed Background Assets with per-language packs (On Demand Resources deprecated); Safari web extensions buildable in Xcode Cloud without a Mac; Safari 27 `<model>` element. [Apple]

### 1.3 Things that got harder or were removed (2026)

| Change | Who it hits | Source |
|---|---|---|
| **macOS 27.3 permission overhaul.** "Device Control and Data Access" split into *Accessibility* and *System & App Protection Override*. Full Disk Access can be limited to folders. "Ask every time" option. Menu bar indicator when one app controls another. Entitlements promised for backup apps and assistive tech to keep old onboarding; "known apps" unaffected; existing grants kept. Deep link to the Full Disk Access pane no longer works. Press frames it as aimed at AI agent apps | Window managers, launchers, clipboard tools, automation, screen and input utilities, cleaners, backup, AI agents. Onboarding flows must change | [Apple] https://developer.apple.com/news/?id=oqng0zjk , 27.3 release notes; [Press] MacRumors, 9to5Mac, MacStories ("better than I feared") |
| Apps can no longer read the TCC database; access to other teams' app data and group containers is denied by default with no prompt | Cleaners, migration and inspection tools | [Apple] macOS 27 release notes |
| `launchd` ignores quarantined plists | Installers and helpers | [Apple] |
| Pasteboard privacy: the developer-preview switch was removed in 27.2. Whether the paste alert is enforced for all apps is **unconfirmed** | Clipboard managers | [Apple] 27.2 notes; [Unverified] enforcement |
| UIKit apps built with the 27 SDK must use the scene life cycle and include a launch screen or they fail or are rejected | Old iOS codebases | [Apple] |
| `canOpenURL:` deprecated; On Demand Resources deprecated; `FileDocument` deprecated; DVDPlayback removed from SDK; AFP client gone (Time Capsule backups end); AirPort Utility dropped from clean installs; encrypted HFS+ on notice | Assorted | [Apple]; AFP [Press] |
| Liquid Glass opt-out key `UIDesignRequiresCompatibility`: Apple staff said it would be removed in "the next major release". Forum reports say it is not honoured for apps built with the 27 SDK | Apps that postponed the redesign | [Unverified] Apple developer forums via search |
| Menu item icons hidden by default on macOS 27 and iPadOS 27 (reverses Tahoe) | Apps that added icons for Tahoe | [Apple] |
| Spotlight menu bar icon removed in a 27.0 beta | Users | [Unverified] single site |

### 1.4 Distribution and policy (2026)

- **PCC free tier** tied to Small Business Program and under 2 million downloads. [Apple]
- **App Review Guidelines, 16 Oct 2026**: new 2.3.14 (creative assets), new 2.5.19 (hidden or dormant features), 1.2 clarified, 3.1.1(a) external-link entitlements merged, section 5 child-safety removals; separate post on nonconsensual intimate imagery and bait-and-switch apps. [Apple] https://developer.apple.com/news/?id=92th7e5i
- **June 2026 guideline update** reportedly tightened 4.3(b) spam so Apple can remove live low-value and copycat apps. [Press, blogs]
- **Age ratings and age assurance**: new rating questions were due 31 Jan 2026 [Apple]; more content descriptors coming (2 Nov 2026 post) [Apple]. Texas SB 2420 status conflicting in sources; Apple reportedly blocks 18+ downloads for unverified users in Australia, Brazil, Singapore [Unverified].
- **SDK minimums**: Xcode 26 SDK required since 28 Apr 2026; minimum deployment target iOS 13 since 9 Sep 2026. [Apple]
- **US link-outs**: on 13 Aug 2026 Apple proposed to the court a commission of 15% (10% for partner programs and renewals, 5% for Small Business Program) on web purchases after an in-app link. Not approved as far as I can tell. [Press] MacRumors
- **EU**: from 1 Oct 2026 the Core Technology Fee is reportedly replaced by a 5% Core Technology Commission; reported App Store rates 26% (Apple IAP), 20% (alternative processor), 15% (link-out), lower for small developers. [Press, blogs; not confirmed on Apple pages]
- **Other storefronts**: China 25%/12% from March 2026; Taiwan storefront changes 29 Oct 2026 [Apple headline only]; Brazil link-out terms June 2026. [Press]
- Updated Developer Program License Agreement 13 Oct 2026; tax and price update 17 Nov 2026. [Apple, headlines only]

---

## 2. The 2025 cycle (macOS 26 Tahoe, iOS 26, iPadOS 26)

Verified against Apple's WWDC25 documentation hub and framework platform metadata unless marked.

| Capability | What it does | Platforms / min OS | Limits | Known third-party use | Under-used? |
|---|---|---|---|---|---|
| **Foundation Models** | On-device LLM: text, guided generation into Swift types, tool calling | iOS, iPadOS, macOS, visionOS 26 | Apple Intelligence devices; small context | See list in 1.2 | Medium. Common as a garnish, rare as the core of a product |
| **SpeechAnalyzer / SpeechTranscriber / DictationTranscriber** | Fast on-device long-form speech to text. 2026 added file and capture input providers | iOS, iPadOS, macOS, visionOS 26; tvOS for analyzer | About 30 locales; newest OS only; no custom vocabulary [Press] | Yap CLI; vendor benchmarks claim English accuracy near or better than Whisper small/turbo and about 2x speed [Press, vendor-run] | **High.** Most transcription apps still ship Whisper. Free, fast, no model download |
| **App Intents in Spotlight (Mac)** | Spotlight runs app actions, with parameters and quick keys; `IndexedEntity` puts app entities in Spotlight | macOS 26 | User can toggle apps off | No adoption list found | **High.** Every Mac utility can become keyboard-driven for free |
| **Interactive snippets (`SnippetIntent`)** | Intents show interactive result views | iOS, iPadOS, macOS 26 | — | Unknown | High |
| **Visual Intelligence integration (`IntentValueQuery`)** | App content appears in camera and screenshot visual search | iOS, iPadOS 26; macOS 27 | Apple Intelligence devices | None found | High |
| **AlarmKit** | Real alarms and countdowns that break through silent mode and Focus, with Live Activity | iOS, iPadOS 26 (not macOS) | User authorisation | Small apps: AlarmK, MeetAlarm, Rooster, ToDo Alarm, TARS, Awake, Beyond Alarm, Mornio [Press, marketing pages] | Medium for alarm clocks (crowded). **High** for alarms inside other products: medication, meeting, parking, cooking, travel |
| **Liquid Glass + Icon Composer** | New design language; layered icon tool | All 26 | Opt-out ending (see 1.3) | Universal | Not an opportunity by itself. See complaints |
| **Containerization** | Open-source Swift package: Linux containers in lightweight VMs; `container` CLI reached 1.0 in June 2026 [Press] | macOS 26, Apple silicon | No Compose support [Press] | No third-party GUI apps confirmed | High, developer niche. A polished Mac GUI on top is an open slot |
| **iPad windowing and menu bar** | Free windows, menu bar, pointer changes | iPadOS 26 | Slide Over removed then restored in 26.1; tiling in 26.2 | Universal | Medium. Few iPad apps have real menus or multi-window document flows |
| **iPad local capture, background tasks (`BGContinuedProcessingTask`)** | Record own camera and mic locally during any call; finish long exports in background with progress | iPadOS 26; iOS 26 | — | Unknown | High for creator and export-heavy apps |
| **Live Activities on Mac (mirrored)** | iPhone activities show in Mac menu bar | macOS 26 with iPhone Mirroring | Superseded by native support in 27.3 | — | — |
| **Phone app on Mac, Call Screening, Hold Assist, Live Translation** | System features; call translation API for calling apps [Prior] | 26 | Region and language limits | — | Mostly sherlocking, see section 3 |
| **Wi-Fi Aware** | Peer-to-peer Wi-Fi pairing and transfer with non-Apple devices, no internet | iOS, iPadOS 26 (not macOS) | Entitlement and service declaration; supported hardware. Not EU-only per sources | None found | **High.** Cross-platform AirDrop-style transfer, camera and device links |
| **EnergyKit** | Grid cleanliness and tariff guidance for scheduling loads; EV charging history to Home (2026) | iOS, iPadOS 26 | Limited regions [Prior: US at launch] | Unknown | High but needs hardware or EV tie-in |
| **PermissionKit** | Child asks parent for permission (for example to talk to someone) via Messages | iOS, iPadOS, macOS, visionOS 26 | Family Sharing | Unknown | High, kids apps only |
| **DeclaredAgeRange** | User shares an age band, no birthday | iOS, iPadOS, macOS 26 | Becoming mandatory in some states | Growing because of law | Compliance, not opportunity |
| **Games app, GameSave, TouchController, GKGameActivity, challenges** | Games hub; iCloud saves; on-screen controls | 26 | — | — | Medium, games only |
| **Shortcuts "Use Model" and intelligent actions; Mac automations** | Shortcut steps that call on-device, PCC or ChatGPT models and return typed output [Apple support, Press]. 27 adds "Describe a Shortcut" | 26; 27 | Apple Intelligence devices | Power users | High as a distribution surface: apps with good intents get composed into AI shortcuts |
| **Journal on Mac and iPad** | System app | 26 | — | — | Sherlocking |
| **PaperKit** | Apple's markup canvas (shapes, drawings) | iOS, iPadOS, macOS, visionOS 26 | — | Unknown | High. Annotation in screenshots, PDFs, notes for almost no code |
| **Vision: table recognition, lens smudge detection** | Structured tables from documents | 26 | — | Unknown | High for scanner and receipt apps |
| **GeoToolbox / PlaceDescriptor, WirelessInsights, RelevanceKit, TelephonyMessagingKit** | Place identity across map providers; cellular condition forecasts; watch widget relevance; carrier messaging (iOS 26 only) | 26 | Some entitlement-gated | Unknown | High but narrow |
| **Accessibility Nutrition Labels** | Product page shows supported accessibility features | App Store | — | — | Cheap differentiation |
| **Metal 4, enhanced security, IdentityDocumentServices, SCVideoStreamAnalyzer** | — | 26 | — | — | Specialist |

---

## 3. Sherlocked: what Apple built into the OS

### 2026 (iOS 27, macOS 27, through 27.3)

All [Apple] for the feature; the "who it hurts" column is my inference except where noted.

| Apple feature | Category it squeezes |
|---|---|
| Siri AI with web answers, a Siri app with synced history, memory (27.2), batch actions on mail, files, photos (27.3) | General chatbot wrappers, simple "ask your files or mail" assistants |
| Write with Siri, system-wide proofreading as you type [Press] | Grammar and rewriting utilities |
| Safari Notify Me (watches pages for restocks and price drops) | Page-change monitors, price trackers |
| Safari tab grouping by topic, vertical tabs (27.3), adaptive dark mode (27.3), extensions created from natural language | Tab managers, dark-mode extensions, small single-purpose extensions |
| Describe a Shortcut | Automation builders for non-experts |
| Photos Spatial Reframing, Extend, better Clean Up; photorealistic Image Playground; slideshow maker [Press] | Outpainting, object removal, simple AI image apps |
| Generated subtitles with translation (accessibility) [Press] | Basic captioning apps |
| Visual Intelligence on Mac acting on a window | Screenshot-then-ask tools |
| macOS remembers window positions per external display | Display-layout restorers |
| Native Live Activities in the Mac menu bar; Now Playing, timers, AirDrop there | Menu bar now-playing and timer widgets |
| Apple Cash bill splitting [Press, one article names Splid] | Bill splitters |
| Parental controls: Time Allowances, Schedules, Ask to Browse, setup-time app approval | Parental-control apps |
| Cycle Tracking perimenopause and menopause | Menopause trackers |
| AirPods custom EQ | EQ utilities for AirPods |
| Excluded Apps setting (27.2) | Not a sherlock, but users can hide your app from Siri and Search |
| Finder name suggestions, Markdown previews (27.3) [Press] | Small Finder and Quick Look helpers |

### 2025 (iOS 26, macOS 26)

[Press] MacRumors and TechCrunch "sherlocked" lists, via search summaries.

- Spotlight actions, quick keys and clipboard history: launchers (Raycast, LaunchBar, Alfred) and clipboard managers (Paste, Pastebot). Clipboard retention is capped at 30 minutes, 8 hours or 7 days.
- Wallet flight tracking with Live Activities: Flighty.
- Call recording and transcription: Otter, TapeACall. Call Screening: Robokiller, Truecaller.
- iPad local capture: Riverside-style recorders.
- Xcode model integration: Alex for Xcode.
- Journal on Mac and iPad, Preview on iPad, Phone on Mac, Games app. [Prior]

---

## 4. Complaints and regressions that create openings

| Complaint | Status at Dec 2026 | Evidence quality |
|---|---|---|
| **Launchpad removed** (Tahoe), replaced by a Spotlight "Apps" view. Not restored in 27; a hack re-installs an old Dock binary. 27 also dropped the open/close animation | Open | [Press] AppleInsider, forums |
| **Liquid Glass legibility**: contrast, content bleeding through, large corner radii, icons forced into grey squircles | Partly addressed: 27 has a clear-to-tinted slider, edge-to-edge sidebars, clearer active windows. Icon treatment unchanged | [Apple] for the slider; [Press] for complaints |
| Tahoe put icons on every menu item | Fixed in 27 (hidden by default) | [Apple] |
| **macOS 27 stability**: "buggy mess" thread, Mission Control performance, audio regressions breaking Ableton, external display arrangement not restored (Apple lists this as a 27.2 known issue) | Open; TidBITS advised waiting for 27.3 | [Press] HN, TidBITS; [Apple] 27.2 notes |
| **iOS 27**: battery drain and heat after update, keyboard lag, confusion about which devices get Siri AI | Open | [Press], mostly low-quality roundups |
| **Siri AI gaps**: not in EU on iPhone and iPad, not in China, usage caps with paid tier coming, no third-party actions until spring 2027, under-13s excluded | Open | [Apple] |
| **iPad multitasking**: Split View and Slide Over only work inside the windowing system; snapping is fiddly; calls for a "classic" mode continued through Sept 2026 | Open | [Press] 9to5Mac |
| **Intel cut-off**: Intel Macs end at Tahoe; Rosetta ends for most software in macOS 28; Intel audio plug-ins and printer drivers now trigger warnings | Open, growing through 2027 | [Apple] |
| AFP removal ends Time Capsule backups; AirPort Utility dropped | Open | [Press], [Apple] |
| **27.3 permission prompts**: recurring Accessibility warnings, more onboarding friction for utilities | New | [Apple]; [Press] DEV posts |
| Spotlight clipboard history is short-lived and basic | Open | [Press] |
| Spotlight menu bar icon removed | [Unverified] | single source |

---

## 5. My ranking for a small indie team

Scored on: new capability, low current adoption, no entitlement lottery, fits a one-to-three person team.

1. **ScreenCaptureKit on iOS/iPadOS 27**: in-process capture, MP4 output, 15-second rolling clip buffer, background mode. Direct fit for a screen-recording product line; almost nobody has shipped on it.
2. **Siri AI tool intents and app skills**: cannot ship until spring 2027, so build now. First movers get the feature slots when Apple markets it.
3. **Free Private Cloud Compute + multimodal Foundation Models**: a server-class model with image input and no inference bill below 2 million downloads.
4. **Native Mac Live Activities (27.3)**: one week old; menu bar status for any long-running task.
5. **SpeechAnalyzer**: fast, free transcription; pairs with recording for captions, search and summaries.
6. **Spotlight actions + IndexedEntity on Mac**: free keyboard launcher integration; also feeds Siri AI from 27.3.
7. **Group Purchases / multiseat StoreKit**: team plans with no backend.
8. **Music Understanding**: beat, key and tempo on device; unlocks auto-editing and practice tools.
9. **PaperKit**: system-quality annotation for screenshots and recordings.
10. **AlarmKit embedded in non-alarm apps**.
11. **Wi-Fi Aware**: cross-platform local transfer.
12. **Visual Intelligence integration (now on Mac too)**.
13. **Core AI**: ship your own small models (segmentation, enhancement, local LLM) with Foundation Models ergonomics.
14. **SwiftUI Document APIs + iPad menu bar and windowing**: proper pro document apps across Mac and iPad from one codebase.
15. **iPhone Duo and Touch on Mac**: early "optimized" badges and editorial attention; small bases today.

Risks to weigh against these: the 27.3 Accessibility and Full Disk Access changes raise friction for any Mac utility that controls other apps; Siri AI is unavailable to EU iPhone users and capped; Apple Intelligence features exclude older devices.

---

## 6. What I could not verify

- Any press article in full (proxy blocked every non-Apple host I tried). Press facts rest on search summaries.
- The full 2026 "sherlocked" lists (Cupertino Lens article and a Medium post exist; contents not read).
- Exact EU and US fee terms on Apple's own pages.
- Whether macOS 27 enforces the pasteboard privacy alert for all apps.
- Whether the Liquid Glass opt-out is formally removed in the 27 SDK.
- Adoption numbers for any API. "Under-used" is inference from the absence of visible examples.
- Details of Touch on Mac APIs and Mac Live Activity presentation (Apple's hub is mostly videos).
- iOS 27.1 contents (Apple's support page skipped it).

## 7. Main sources

Apple (read directly):
- https://developer.apple.com/wwdc26/guides/macos/ and /ios/
- https://developer.apple.com/macos/whats-new/ , https://developer.apple.com/ios/whats-new/
- https://www.apple.com/newsroom/2026/06/apple-aids-app-development-with-new-intelligence-frameworks-and-advanced-tools/
- https://www.apple.com/newsroom/2026/06/apple-unveils-next-generation-of-apple-intelligence-siri-ai-and-more/
- https://developer.apple.com/documentation/macos-release-notes/macos-27-release-notes , macos-27_2-release-notes , macos-27_3-release-notes
- https://developer.apple.com/documentation/ios-ipados-release-notes/ios-ipados-27-release-notes
- https://developer.apple.com/documentation/updates , /updates/appintents , /updates/foundationmodels , /updates/speech , /updates/activitykit , /updates/wwdc2025
- https://developer.apple.com/documentation/appintents/siri-ai-developer-preview , /appintents/app-schema-domains
- https://developer.apple.com/documentation/screencapturekit , /screencapturekit/capturing-screen-content-on-ios
- https://developer.apple.com/news/ and the items linked in the text; https://developer.apple.com/news/upcoming-requirements/
- https://developer.apple.com/touch-on-mac/
- https://support.apple.com/en-gb/127257 (macOS 27 update contents)
- Framework pages for platform availability: alarmkit, energykit, wifiaware, permissionkit, declaredagerange, visualintelligence, coreai, evaluations, musicunderstanding, mediadevice, trustinsights, accessoryaccess, diskimagekit, paperkit, spatialpreview, nowplaying, appintentstesting, sirievaluations, suggestedactions, usdkit, statereporting

Press and community (search summaries only):
- MacRumors: macOS Golden Gate removed features (24 Sep 2026); 27.3 Full Disk Access (16 Nov 2026); Live Activities in menu bar (4 Nov 2026); OLED MacBook Pro (28 Oct 2026); link-out fee proposal (13 Aug 2026); iOS 26 apps using Foundation Models (29 Sep 2025); WWDC 2025 sherlocked list (11 Jun 2025); Liquid Glass changes (9 Jun 2026)
- 9to5Mac: macOS 27 everything new (14 Sep 2026); iOS 27.2 (26 Oct 2026); macOS 27.3 (14 Dec 2026); iPadOS multitasking columns (Jul and Sep 2026); Spotlight in macOS 26 (10 Jun 2025)
- MacStories: 27.3 Full Disk Access note; "Use Model" action notes; iOS 26 review
- TidBITS: OS 27.2 (26 Oct 2026). Eclectic Light: macOS 27.3 changes (14 Dec 2026). Michael Tsai: macOS 27.3 (15 Dec 2026)
- TechCrunch: WWDC 2025 sherlocked (10 Jun 2025); iOS 27 features not on stage (9 Jun 2026)
- AppleInsider: Launchpad restore tool; Golden Gate menu icons; Intel app end
- Hacker News: "macOS Golden Gate Is a Buggy Mess"
- GitHub: LiveKit and Vonage ScreenCaptureKit-on-iOS-27 pull requests
- Apple Developer Forums threads on UIDesignRequiresCompatibility (832543, 838637)
