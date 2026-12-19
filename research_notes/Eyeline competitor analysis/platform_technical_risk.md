# Platform and technical risk for a native macOS notch teleprompter (as of 19 Dec 2026)

Reading notes for the report writer:

- "Fetched" means I read the page. "Search snippet" means I only saw the search engine's summary of the page and could not open it; treat those as leads, not confirmed facts.
- These hosts were blocked in this session, so their pages are unverified: macrumors.com, 9to5mac.com, tidbits.com, producthunt.com, dev.to, konsu.dev, cuenotch.com, notchprompter.com, blakecrosley.com. Both of the plan's Liquid Glass sources are on that list.
- Nothing here was tested on a Mac. Every behavioural claim is a developer report or documentation.

## 1. Screen-capture hiding (`NSWindow.sharingType = .none`)

### Takeaway
The plan's caution is justified, but its wording ("ignored by ScreenCaptureKit since macOS 15") is too absolute: 2025–2026 reports show the flag is honoured on some ScreenCaptureKit paths (several say Zoom/Meet/Teams default sharing) and not others (QuickTime, OBS), and Apple offers no guarantee either way. "Hidden from screen sharing" is a per-app, per-OS-build claim that can flip silently, and every competitor already advertises it.

### Cited Findings
- **Thread 792152 verified (fetched).** Title: "On macOS 15.4+, NSWindow with kCGWindowSharingStateSharingNone still captured by ScreenCaptureKit", created July 2025. The poster says that on macOS 15.4+ the window "is still captured by ScreenCaptureKit and appears in the shared content". The accepted Apple DTS reply: "At this time there are no public APIs for preventing screen capture", with a request to file an enhancement request. No workaround and no feedback number posted. — [Apple Developer Forums 792152](https://developer.apple.com/forums/thread/792152)
- **Thread 859592 verified, but the plan's description of it is a paraphrase (fetched).** Real title: "Detecting or restricting ScreenCaptureKit capture of a specific app's windows". The poster (enterprise/MDM context) writes "NSWindow.sharingType = .none no longer seems to exclude a window from ScreenCaptureKit on macOS 15 and later… Tested on macOS 26.3.1 (Apple silicon)". The DTS replies I could read (Quinn) cover Endpoint Security and MDM only: there is no ES event for screen capture (existing request FB23686961), and nothing on MDM. I saw no Apple answer on whether the `.none` behaviour is intended. — [Apple Developer Forums 859592](https://developer.apple.com/forums/thread/859592)
- **The behaviour is inconsistent, not uniformly "ignored" (fetched).** A November 2025 thread reports that Apple's own ScreenCaptureKit sample *initially omits* an app whose window uses `NSWindowSharingNone`; the window only appears after toggling the capture type or filter, while QuickTime screen recording captures it immediately. DTS asked for a bug report; filed as FB21115847. macOS version not stated. — [Apple Developer Forums 808016](https://developer.apple.com/forums/thread/808016)
- **Open-source teleprompter claims Zoom hiding works on macOS 26 (fetched).** Its README says `sharingType = .none` "excludes the panel from ScreenCaptureKit, the capture path Zoom, Teams and Chrome all use", "Confirmed working end to end against Zoom screen sharing on macOS 26, including over a fullscreen slideshow". Caveats it states: "Zoom changes its capture path from time to time", so this is "a point-in-time result, not a guarantee"; the menu-bar icon "is drawn by macOS and cannot be hidden from capture". Only Zoom was actually tested. — [laithob-web/teleprompter](https://github.com/laithob-web/teleprompter)
- **Open-source AI overlay states the split (fetched).** README section "Invisibility — honest limits": the flag "hides the overlay from **default** Zoom/Meet/Teams screen-share (the common case)" but "does **not** hide it from ScreenCaptureKit-based recorders (OBS, QuickTime) on macOS 15+", nor from the user's own local screenshots. A search snippet of the same README adds that Cluely "has the identical limitation". — [Julminus/cue](https://github.com/Julminus/cue)
- **Conflicting reading of a macOS 26.3 test (fetched vs search snippet).** A Rust Cluely clone's PR (merged 8 Oct 2026) tested "Capture exclusion on macOS 26.3". My fetch of the PR reported the overlay absent in all three paths when hidden: `screencapture`, ScreenCaptureKit `SCScreenshotManager`, and `CGWindowListCreateImage`. The search engine's summary of the same PR said the overlay stayed visible in ScreenCaptureKit. The author did not test a real meeting app or QuickTime. Treat this source as unresolved. — [cluely-rs PR #14](https://github.com/jayamartinez/cluely-rs/pull/14)
- **Cluely's own claim is conditional (search snippet).** Its docs say it is invisible on screen-sharing software "as long as the software respects the Windows and MacOS default" for such overlays. — [Cluely undetectability guide](https://docs.cluely.com/feature/undetectability)
- **Competing teleprompters market the same promise.** Textream (free, MIT) has a "Hide from screen share" toggle (fetched) — [f/textream](https://github.com/f/textream). NotchPrompter's page title is "Teleprompter for Mac, Invisible to Screen Sharing" (search snippet) — [notchprompter.com](https://notchprompter.com/). A 2026 comparison titled "Every Mac teleprompter app, tested: only a few can survive a screen share" reportedly finds Notchie and Textream invisible in screen shares (search snippet; page blocked) — [konsu.dev](https://konsu.dev/blog/mac-teleprompter-apps-compared/)
- **Window-only sharing is the commonly recommended mitigation (search snippet, vendor source).** One vendor guide advises sharing a single window or tab so other windows stay private; another warns that apps capturing the whole screen may still show the prompter. — [1moment.io](https://1moment.io/en/blog/invisible-teleprompter-zoom-google-meet); [goteleprompter.com](https://goteleprompter.com/for/zoom/)
- **Unconfirmed mechanism (search snippet).** A blog post attributes the macOS 15 change to how WindowServer composites windows and says the flag still works against legacy APIs such as `CGWindowListCreateImage`. — [Product Hunt post by Nikita Orlov](https://www.producthunt.com/p/jobpath/how-apps-hide-windows-from-screen-capture-and-what-broke-in-macos-15)

### Inferences
- The reports fit one pattern: whether a `.none` window is excluded depends on how the capturing app builds its ScreenCaptureKit filter or which capture path it uses. That would explain Zoom "works" and QuickTime/OBS "doesn't" on the same OS. This is my reading, not an Apple statement.
- Apple's only on-record position is "no public APIs for preventing screen capture". There is an open bug (FB21115847) about the inconsistency, and Apple could resolve it in either direction; a fix that makes ScreenCaptureKit consistently include such windows would remove hiding for every app at once.
- Window/app-only sharing should be the most robust mitigation because the overlay is a different app's window, but I found no independent per-app test of it. The plan's Phase 0 capture matrix is the right step and should be treated as a go/no-go gate, not a formality.
- A feature that every free competitor also claims, and that nobody can guarantee, is a parity item and a support liability, not a differentiator. With a no-trial, 3-day-refund model, a Zoom update that breaks hiding turns directly into refunds.
- The plan's "no private APIs" rule is sound: I found no evidence of a private API or entitlement that restores hiding, and no source describing one in use.

### Gaps
- No verified per-app matrix for macOS 15.x, 26.x or 27 covering Meet in Chrome/Safari, Teams, Slack, Loom, Screen Studio, CleanShot or screenshots. The one article that appears to have tested this (konsu.dev) was blocked.
- No report specific to macOS 27. All dated evidence stops at macOS 26.3.x.
- No Apple statement on whether the macOS 15 behaviour is intentional.
- I could not confirm how Cluely actually renders its overlay on macOS; a review's "Metal GPU hooks" claim is unverified.

## 2. Voice follow (SpeechAnalyzer / SpeechTranscriber vs SFSpeechRecognizer, alignment, targets)

### Takeaway
Word-by-word follow is feasible and already shipped by several free apps, but it is the hardest module to make reliable, and the plan must maintain two different speech stacks. The <300 ms highlight lag is plausible only if driven by volatile (partial) results; I found no measurements that confirm it, and none for the <3% CPU target.

### Cited Findings
- **SpeechAnalyzer requires macOS 26.0+**; volatile results are optional, "delivered almost as soon as they're spoken but… less accurate guesses", and refined as more audio arrives. By default only final results are delivered. (search snippet of Apple docs and WWDC25 session 277) — [SpeechAnalyzer docs](https://developer.apple.com/documentation/speech/speechanalyzer.md); [WWDC25 session 277](https://developer.apple.com/videos/play/wwdc2025/277/)
- **Final-result latency is seconds, not milliseconds (fetched; developer measurements).** One developer measured end-of-speech to final transcript at avg 2.2 s (n=11), improving to avg 1.45 s with `prepareToAnalyze`, ranging 0.05–3 s. Apple's reply pointed to the "Improve responsiveness" docs and `prepareToAnalyze(in:)`. No separate latency figure for volatile results was reported. Unverified community tips in the thread: feed 16 kHz mono (resampling from 48 kHz "adds about 200ms"), act on stabilised volatile results. — [Apple Developer Forums 794720](https://developer.apple.com/forums/thread/794720)
- **Volatile results lack audio time ranges (thread title only).** A forum thread is titled "[26] audioTimeRange would still be interesting for .volatileResults in SpeechTranscriber". — [Apple Developer Forums 794510](https://developer.apple.com/forums/thread/794510)
- **Language coverage is about 10 languages / ~30 locales, and the reported list is unreliable (search snippets).** A developer query on macOS 26.5.2 returned 30 locales; a guide lists English, French, German, Italian, Spanish, Portuguese, Japanese, Korean, Chinese and Cantonese. — [quill issue #448](https://github.com/woosublee/quill/issues/448); [Notey guide](https://noteymeet.com/guides/transcription-languages-mac). Developers report Arabic listed as supported when it was not, and `supportedLocale(equivalentTo:)` returning nil for Polish. — [Apple Developer Forums 797835](https://developer.apple.com/forums/thread/797835). Another app's picker offered 6 languages SpeechTranscriber could not handle. — [Logue issue #41](https://github.com/bitwize-ai/Logue/issues/41)
- **`supportedLocales` is empty "if the device does not support the transcriber" (search snippet of Apple reference mirror).** — [apple-dev-docs mirror](https://github.com/Averyy/apple-dev-docs/blob/main/documentation/Speech/speechtranscriber/supportedlocales.md)
- **SFSpeechRecognizer one-minute limit (search snippets).** Apple's docs say the framework stops tasks lasting longer than one minute. WWDC 2019 said the limit does not apply on-device and that all Macs are supported for on-device recognition, with "over 10 languages" on-device. Developers still report on-device tasks ending. — [SFSpeechRecognizer docs](https://developer.apple.com/documentation/speech/sfspeechrecognizer.md); [WWDC19 session 256](https://developer.apple.com/videos/play/wwdc2019/256); [Apple Developer Forums 131940](https://developer.apple.com/forums/thread/131940)
- **Textream, the reference open-source implementation (fetched).** 4.6k stars, MIT, 204 commits, 47 open issues and 45 open PRs, requires macOS 15+, Apple Silicon and Intel. Its README warns that macOS speech recognition "may" send microphone audio to Apple depending on Mac, language and availability. — [f/textream](https://github.com/f/textream)
- **Textream's matcher is fragile (fetched; reporter's reading of the code, no maintainer reply).** Issue #171 (9 Dec 2026, Textream 1.8.0, macOS 15.3): the matchers look only ~5 positions ahead; `restartTask()` runs about every 55 seconds; once the speaker skips or paraphrases beyond the window "tracking never re-anchors" and recovery needs a click. Reproduced in a Python port. — [textream issue #171](https://github.com/f/textream/issues/171)
- **Other documented failure modes (search snippets).** A Textream fork's PR says the old matcher never recovered from recognizer restarts and transcript resets, "likely the main real-world failure". — [PlaybookMediaLLC/textream PR #1](https://github.com/PlaybookMediaLLC/textream/pull/1). Another fork notes a single stray common word ("I", "the", "and") could "teleport the cursor" permanently; fixed with sequence-coherent alignment. — [JackyJiang08/ai-teleprompter](https://github.com/JackyJiang08/ai-teleprompter)
- **A more robust published design exists (fetched).** laithob-web/teleprompter uses SpeechAnalyzer plus "gapped local alignment (Needleman–Wunsch style, free start)" over a forward-biased window, reporting average error of 0.04 words at 10% word-error rate and 1.93 words at 40% (author's own benchmark). — [laithob-web/teleprompter](https://github.com/laithob-web/teleprompter)
- **Mic coexistence with call apps is a known source of bugs (search snippets; developer reports).** Zoom changing the device sample rate, Bluetooth profile switches or default-input changes post `AVAudioEngineConfigurationChange`; a handler that restarts the engine but keeps the old tap format silently stops capturing. — [aletheia issue #261](https://github.com/mgwedd/aletheia/issues/261); [vocamac PR #432](https://github.com/VocaHQ/vocamac/pull/432). A forum post says voice processing can clash with another app using it at the same time, such as Zoom. — [Apple Developer Forums, AVAudioEngine tag](https://developer.apple.com/forums/tags/avaudioengine)

### Inferences
- The plan's aligner (4–8 word tail, −10/+60 window, phonetic key, backward moves gated) is materially better designed than Textream's ~5-position lookahead, and addresses the specific failures in the issue trackers. The plan does not address the stray-common-word jump or CJK tokenisation.
- The plan's "restart the recognition session on errors and finals without losing the cursor" is the right requirement; restarts are where shipped apps lose their place.
- The 300 ms target depends entirely on volatile-result latency, which no source quantifies. On the SFSpeechRecognizer path (macOS 14–15) partial-result latency and quality are a separate unknown. Expect two quality tiers and two test matrices.
- The plan's three-accent test (Indian, US, UK English) is a genuine risk item: I found no data on SpeechTranscriber accuracy for Indian English.
- Opening a plain input tap (no voice processing) alongside Zoom/Teams is the normal pattern and should work, but format-change handling must be built in from the start. The plan's edge-case list mentions "a call app already using the microphone" but not sample-rate/config changes or Bluetooth headsets.
- The privacy claim "no audio leaves the Mac" is only safe if `requiresOnDeviceRecognition = true` is enforced and Voice mode is disabled otherwise, as the plan specifies.

### Gaps
- No measured latency for volatile results; no CPU or memory figures for continuous SpeechAnalyzer or SFSpeechRecognizer use. The <300 ms and <3% CPU targets are unverified.
- Whether SpeechTranscriber works on Intel Macs running macOS 26 is unconfirmed. If it does not, Intel users on macOS 26 need the legacy provider, which the plan's version-based split (26+ → SpeechAnalyzer) would not handle.
- No source on SpeechTranscriber changes in macOS 27.
- The dev.to article "SpeechAnalyzer on a live mic: the 5 things the docs don't tell you" was blocked.

## 3. Notch overlay (APIs, window level, OS breakage)

### Takeaway
The notch overlay is the lowest-risk pillar: more than a dozen shipping apps do it, including several open-source ones. I could not verify the specific AppKit API details from Apple's documentation in this session, and I found no report of macOS 26 or 27 restricting drawing around the notch.

### Cited Findings
- **Many apps already ship notch overlays on macOS 14–27 (search snippets).** Notch teleprompters found: Textream, NotchPrompter, CueNotch, Notchie, Aira, NotchCue, Notchy, Tele, OpenTeleprompter, Teleprompter Island. CueNotch's App Store listing mentions interface improvements for macOS 27 and a macOS 14 minimum. — [CueNotch on the App Store](https://apps.apple.com/us/app/cuenotch-notch-teleprompter/id6760926058?mt=12); [jpomykala/NotchPrompter](https://github.com/jpomykala/NotchPrompter); [saadafaqk/notchcue](https://github.com/saadafaqk/notchcue)
- **Tahoe-era breakages in the leading open-source notch app were feature-level, not window-level (search snippets).** boring.notch issues on macOS 26: album art not showing in the closed notch after 26.0.1 (#794), file shelf failing on 26.3 (#1044, open), menu bar icon setting ignored (#781, fixed in 2.7 RC 3). — [boring.notch #794](https://github.com/TheBoredTeam/boring.notch/issues/794); [boring.notch #1044](https://github.com/TheBoredTeam/boring.notch/issues/1044); [boring.notch #781](https://github.com/TheBoredTeam/boring.notch/issues/781)
- **macOS 26 changed notification banner delivery, affecting notch apps that mirror notifications; users may need to re-grant Accessibility after upgrading (search snippets).** — [mac-notch-troubleshooting](https://github.com/Aissathethird/mac-notch-troubleshooting); [korinotch.com comparison](https://korinotch.com/blog/top-3-macos-notch-apps.html)
- **A laithob-web note relevant to the plan's window design (fetched):** the overlay was confirmed over a fullscreen slideshow on macOS 26, and auxiliary windows (alerts, file picker, status menu) each need the sharing flag set separately. — [laithob-web/teleprompter](https://github.com/laithob-web/teleprompter)

### Inferences
- The breakages reported for notch apps on Tahoe involve media, drag-and-drop and notifications, none of which this product uses. A text panel under the notch has a small OS-dependency surface.
- The plan's fake-notch fallback for non-notch Macs and external displays matches what competitors do (one competitor has a blog post titled "Does Your Mac Need a Notch to Use a Notch Teleprompter?").
- The menu-bar icon cannot be hidden from capture (per laithob-web), which slightly undermines "invisible" positioning even when the panel is hidden.

### Gaps
- I did not verify `NSScreen.safeAreaInsets`, `auxiliaryTopLeftArea`/`auxiliaryTopRightArea`, or the exact window level and collection behaviour needed over fullscreen apps against Apple documentation (the doc page fetch returned 404). These are long-standing public APIs as far as I know, but that is from memory, not a source.
- No source on macOS 27 menu-bar or notch-area behaviour changes for third-party windows.
- NotchNook and Alcove specifics (implementation, breakage history) were not found.

## 4. Liquid Glass (`glassEffect`, macOS 27 changes)

### Takeaway
Apple revised Liquid Glass in macOS 27 after criticism of Tahoe, and apps using system materials reportedly pick up the changes automatically, which supports the plan's "native materials, not imitations" rule. I could not open either article the plan cites, and found no information on API-level changes to `glassEffect` in macOS 27.

### Cited Findings
- **The MacRumors article the plan cites exists at that URL with that title (search result only; host blocked).** — [MacRumors, 10 Jun 2026](https://www.macrumors.com/2026/06/10/how-liquid-glass-is-changing-in-ios-27/)
- **The plan's 9to5Mac URL did not appear in search results and could not be fetched.** 9to5Mac's 8 June 2026 announcement article did appear. — [9to5Mac, 8 Jun 2026](https://9to5mac.com/2026/06/08/apple-announces-macos-golden-gate-27/)
- **Reported macOS 27 changes (search snippets):** a system Liquid Glass transparency slider; sidebars extend to the window edge and sidebar icons regain colour; uniform toolbar; more consistent corner radii. — [Neowin](https://www.neowin.net/news/apple-finally-brings-the-slider-for-liquid-glass-and-many-other-changes/); [Cult of Mac](https://www.cultofmac.com/news/liquid-glass-changes-ios-27-macos-27); [Gizmodo](https://gizmodo.com/apple-fixes-the-illegible-liquid-glass-elements-on-macos-2000768705)
- **Apps reportedly get the refinements automatically on macOS 27 without code changes or recompiling (search snippet).** — [iDrop News](https://www.idropnews.com/news/apple-fixes-liquid-glass-ios-27-macos-golden-gate/265049/)

### Inferences
- The look changed between macOS 26 and 27 and users can now adjust system transparency, so the overlay's appearance will differ across OS versions and user settings. The plan's own tint layer (the "Glass" 0–100 setting) is the right safeguard for text legibility.
- Supporting macOS 14–15 with a material fallback, 26 with first-generation Liquid Glass, and 27 with the revised version means three visual targets to test in light and dark. This is a schedule cost more than a feasibility risk.
- The plan's "edge-to-edge glass sidebar" matches the reported macOS 27 sidebar change; on macOS 26 the system sidebar will look different.

### Gaps
- `glassEffect` / `GlassEffectContainer` availability (macOS 26.0+) is from memory; the Apple documentation page returned no content. No source found on new or deprecated glass APIs in the macOS 27 SDK.
- Whether the system transparency slider affects custom `glassEffect` views in third-party overlays is unknown.

## 5. Keynote / PowerPoint presenter notes via Apple Events

### Takeaway
Both apps expose the needed properties in their scripting dictionaries, but every source I found is old, and none confirms behaviour during a live slideshow in current Keynote or the current PowerPoint for Mac. This needs a one-day spike before it is promised; it currently sits in week 4 of the plan with no earlier validation.

### Cited Findings
- **Keynote exposes `presenter notes` per slide and a document-level `current slide` (search snippets; pages up to ~12 years old).** Working example: `presenter notes of current slide of front document`. `current slide` is documented as "The currently selected slide, or the slide that would display if the presentation were to be started". — [iWork Automation: presenter notes](https://iworkautomation.com/keynote/slide-presenter-notes.html); [iWork Automation: slide](https://iworkautomation.com/keynote/slide.html)
- **PowerPoint exposes the running show position (search snippets; sources target PowerPoint 2004 and 2011).** `current show position of slide show view of slide show window of active presentation`. — [MacScripter thread](https://macscripter.net/viewtopic.php?id=10653); [rse/slideshow connector script](https://github.com/rse/slideshow/blob/master/connector-osx-ppt2011.scpt)
- **Textream does not read live notes (fetched).** It imports presenter notes from a dropped .pptx file; for Keynote and Google Slides it tells users to export to PowerPoint first. — [f/textream](https://github.com/f/textream)
- **A dedicated competitor guide exists for Keynote presenter notes while presenting on Mac (search result only).** — [gliderail.app](https://gliderail.app/guides/keynote-presenter-notes-mac/)

### Inferences
- Live slide-synced notes is the one feature in the plan that the leading free competitor does not have, so it is the most plausible differentiator, and also the least verified pillar.
- The documented meaning of Keynote's `current slide` (editor selection, or the slide that would display) leaves open whether it tracks the slide on screen during playback. That is exactly the behaviour the plan depends on.
- Polling two apps by Apple Events every 250 ms is likely fine for CPU but adds Automation permission prompts (one per target app); users who deny once must fix it in System Settings.
- The plan lists `com.apple.security.automation.apple-events` as needed; for a non-sandboxed hardened-runtime app that entitlement plus the usage string is the standard requirement (from memory, not sourced here).

### Gaps
- No current (2025–2026) source confirming Keynote or PowerPoint for Mac scripting behaviour during a running slideshow, build steps within a slide, or PowerPoint's notes text path.
- No information on whether Microsoft's current PowerPoint for Mac has changed or reduced AppleScript support.
- Google Slides (browser) is not covered by the plan and has no Apple Events path.

## 6. KeyboardShortcuts, Sparkle, notarisation and Gatekeeper

### Takeaway
The distribution stack is standard and maintained. Two items need attention: Intel support (macOS 27 is Apple silicon only) and a reported Developer ID intermediate certificate expiry on 1 February 2027, which falls inside or just after the planned build window.

### Cited Findings
- **Sparkle 2.8 added macOS 26 Tahoe compatibility and a refreshed update window; 2.9.x releases exist and 2.10.0-beta.1 is listed (search snippets).** — [Sparkle 2.8.0 notes](https://newreleases.io/project/github/sparkle-project/Sparkle/release/2.8.0); [Sparkle releases](https://www.github.com/sparkle-project/Sparkle/releases)
- **KeyboardShortcuts: tag 3.0.1 exists; the main branch built with Swift 6.2 on 7 Jul 2026 and failed with Swift 6.0 / Xcode 16.2 (search snippets of Swift Package Index build logs).** — [Swift Package Index build](https://swiftpackageindex.com/builds/C328FF09-C460-4BCB-BEB8-981B8033A978)
- **macOS 26.5 had a bug with menu-item keyboard shortcuts lacking modifier keys, fixed in 26.6 beta 4 per an Apple engineer (search snippet).** Not specific to the library. — [Apple Developer Forums 832800](https://developer.apple.com/forums/thread/832800)
- **macOS 27 "Golden Gate" runs only on Apple silicon (M1 or newer); Intel Macs stop at macOS 26 Tahoe. macOS 27 is the last release with full Rosetta 2 (search snippets, multiple outlets).** — [MacRumors compatibility](https://www.macrumors.com/2026/06/08/will-my-mac-run-macos-27/); [TechRadar](https://www.techradar.com/computing/mac-os/its-official-your-intel-mac-wont-get-macos-27-with-macos-tahoe-26-marking-the-end-of-an-era); [AppleInsider](https://appleinsider.com/articles/26/06/12/how-and-when-macos-will-finally-stop-support-for-intel-apps)
- **Developer ID intermediate certificate reportedly expires 1 Feb 2027 (search snippet of a single blog, citing Apple developer news of 1 Oct; unverified).** .pkg installers signed with affected certificates stop installing after that date; already-notarised apps with secure timestamps reportedly keep working. The same post mentions a new `spctl` purge command and no new notarisation requirements. — [blakecrosley.com](https://blakecrosley.com/blog/macos-27-golden-gate-release)
- **Since macOS 15, the Control-click Gatekeeper bypass is gone, so unsigned/un-notarised builds are painful for users (search snippet).** — [Eclectic Light](https://eclecticlight.co/2024/08/10/gatekeeper-and-notarization-in-sequoia/). Unsigned boring.notch triggers "Apple could not verify" while signed commercial notch apps do not. — [korinotch.com](https://korinotch.com/blog/boring-notch-not-opening-fix.html)

### Inferences
- Developer ID + notarisation + Sparkle is the right route and is how the signed commercial notch apps avoid Gatekeeper friction.
- Supporting Intel means supporting only macOS 14–26 on that hardware, with unknown SpeechTranscriber availability (section 2). Intel adds a test device and a possible third speech-path case for a shrinking audience; dropping it would simplify v1.
- The plan ships a DMG, not a .pkg, so the certificate expiry should not block installs, but the team should confirm which intermediate their Developer ID certificate chains to before signing a release in January–February 2027.
- The plan says "latest stable Xcode, Swift 6 language mode"; KeyboardShortcuts' main branch needing Swift 6.2 is consistent with that but rules out older toolchains on CI.

### Gaps
- Could not read KeyboardShortcuts' releases or issues directly; no confirmed statement on macOS 26/27 problems or on whether it still needs no Accessibility permission.
- The Developer ID certificate expiry rests on one unfetched blog; check Apple's developer news.
- No source on Sparkle behaviour under macOS 27 specifically.

## 7. Sherlocking risk (Apple, Zoom, Teams, Meet)

### Takeaway
I found no evidence that Apple, Zoom, Teams or Meet has shipped or announced a native teleprompter, notch presenter-notes or eye-contact feature as of December 2026. The larger and more immediate redundancy risk is the crowd of free and cheap third-party notch teleprompters.

### Cited Findings
- **No Apple teleprompter found.** A targeted search for macOS 27 / iOS 27 / Keynote / FaceTime teleprompter features returned only third-party apps. A third-party blog states Apple ships no built-in teleprompter on any Mac (search snippet, ~130 days old). — [tellieapp.com](https://tellieapp.com/blog/mac-notch-teleprompter)
- **Apple's adjacent features:** Presenter Overlay (macOS 14+, Apple silicon) composites the presenter over the shared screen in FaceTime and compatible apps; Keynote can be presented within a FaceTime call with presenter notes editable (search snippets of Apple Support). — [Apple Support: Presenter Overlay](https://support.apple.com/en-euro/guide/facetime/fctm6333f4bd/mac); [Apple Support: Keynote during FaceTime](https://support.apple.com/guide/keynote/present-during-a-facetime-call-tan8081a4c0d/mac)
- **No eye-contact correction in macOS video effects (search snippet, third-party).** — [notchbird.com](https://notchbird.com/mac-teleprompter-under-camera/)
- **Zoom, Teams, Meet (search snippets, mostly from teleprompter vendors):** Zoom has no native teleprompter despite long-standing forum requests; Teams shows notes in a pane with PowerPoint Live; Meet shows Google Slides speaker notes to the presenter when presenting a Slides tab (announced January 2023). — [orateapp.co](https://orateapp.co/blog/teleprompter-for-zoom); [pronoto.ai](https://pronoto.ai/blog/use-notes-in-google-meet); [sharespeak.co](https://sharespeak.co/teleprompter-for-zoom)
- **The category is crowded.** A 2026 comparison covers "12 apps"; another covers every Mac teleprompter app (search results). Free open-source options include Textream (4.6k stars, fetched), NotchPrompter, OpenTeleprompter, Tele and several 2026 clones. — [sharespeak.co comparison](https://sharespeak.co/best-teleprompter-mac); [f/textream](https://github.com/f/textream); [gauransh18/notchprompter](https://github.com/gauransh18/notchprompter); [magnram/notchprompter](https://github.com/magnram/notchprompter)

### Inferences
- Probability that Apple ships a notch teleprompter in the next 12–18 months: low, in my judgement. The basis is absence of any announcement or rumour in what I could search, plus Apple's 2023 Presenter Overlay showing it invests in presenting features without having added a script reader. This is a judgement, not a measured probability, and my search could not reach the main Apple news sites.
- Teams' PowerPoint Live and Meet's Slides notes already cover "see my notes while presenting" for users inside those ecosystems, which narrows the audience for the Slides mode to Keynote and desktop PowerPoint users on Zoom or recording.
- Being made redundant by a free open-source app is the more realistic threat than Apple: the differentiators left are tracking reliability, live slide notes and polish.

### Gaps
- Could not read macOS 27 / iOS 27 feature lists or WWDC 2026 coverage directly (news hosts blocked), so "nothing announced" is based on search results only.
- No information on iPhone Continuity Camera changes in iOS 27 / macOS 27.

## 8. Is a ~6-week v1 timeline realistic?

### Takeaway
I found no published build timelines for comparable apps, so this is judgement: a basic notch teleprompter in six weeks is credible (many clones exist), but the full plan scope with its stated quality bars across macOS 14–27 and Intel is unlikely to fit without cuts.

### Cited Findings
- **Low barrier for the basic product:** multiple small open-source notch teleprompters with voice follow appeared in 2026. — [gauransh18/notchprompter](https://github.com/gauransh18/notchprompter); [saadafaqk/notchcue](https://github.com/saadafaqk/notchcue); [lucianodiisouza/notchy-desktop-macos](https://github.com/lucianodiisouza/notchy-desktop-macos)
- **Narrower scope is common:** NotchCue requires Apple Silicon and macOS 26+ and uses only SpeechAnalyzer (search snippet) — [saadafaqk/notchcue](https://github.com/saadafaqk/notchcue). Textream requires macOS 15+ (fetched) — [f/textream](https://github.com/f/textream)
- **Maturity takes longer than v1:** Textream at 204 commits and version 1.8.0 still has 47 open issues, including unrecovered tracking loss reported in December 2026. — [f/textream](https://github.com/f/textream); [textream issue #171](https://github.com/f/textream/issues/171)

### Inferences
- Scope items that multiply test effort: two speech engines; three design targets (14–15 fallback, 26, 27); Intel plus Apple silicon; a 10-app × 2-mode × 3-OS capture matrix run twice; two presentation apps over Apple Events; licensing with device activation; a 20-creator beta in week 5 with fixes in week 6.
- The schedule allots one week to voice tracking, the module where shipped competitors still fail after many releases, and tests it against three accents in two noise conditions.
- Cuts that would make six weeks more plausible, each of which contradicts a "do not reopen" decision in the brief and so needs the owner's call: macOS 26+ only (one speech engine, one glass API), Apple silicon only, PowerPoint deferred to 1.1.
- The two riskiest unknowns (capture hiding per app; live Keynote/PowerPoint notes) can each be settled by a spike of a day or two. Phase 0 covers the first but not the second.

### Gaps
- No developer account of how long a comparable app took to build. The one build write-up found (Teleprompter Island) did not discuss timelines in the snippet I saw.
