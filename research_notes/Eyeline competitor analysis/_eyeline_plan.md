# Eyeline — build plan for Claude Code

Dec 19, 2026 · @Milan

## Brief

Build **Eyeline**, a native macOS teleprompter that grows out of the MacBook notch, right under the camera, so the speaker reads a script while looking into the lens. It follows the speaker’s voice word by word, collapses back into the notch when idle, and shows Keynote or PowerPoint speaker notes for the current slide. Publisher: Inertia Projects. Target: v1.0 in about six weeks.

**Decisions already made (do not reopen)**

| Topic | Decision |
| --- | --- |
| Name | Eyeline |
| Platform | macOS only, native Swift. Works on MacBooks with and without a notch, and on external displays |
| v1.0 scope | Notch overlay, voice-follow / constant-speed / manual scrolling, script library, global hotkeys, presenter mode (Keynote + PowerPoint notes, cue cards), hidden from screen capture where macOS allows it |
| Look | Apple Liquid Glass, macOS 27 style, light and dark (Design system section) |
| Distribution | Direct download only: Developer ID signed, notarised, Sparkle updates. No Mac App Store for now |
| Pricing | One-time licence: $9.99 for 2 Macs, $19.99 for 4, $29.99 for 6. No free trial; 3-day refund guarantee |
| Product | Standalone, not bundled with FileCaddy or SkyDrift |
| Privacy | No account, no analytics on scripts, no audio or text leaves the Mac. Crash reports opt-in |

**Known platform risk, read first.** Hiding a window from screen sharing is no longer guaranteed on macOS. Since macOS 15, `NSWindow.sharingType = .none` is reported to be ignored by ScreenCaptureKit, the API most modern recorders use, and Apple’s developer support says there is currently no public API to prevent screen capture. Phase 0 measures exactly which apps still hide the window, and the product copy only claims what was verified. See Phase 0 and the capture matrix.

## How to work

Work phase by phase. Finish each phase’s acceptance criteria and show a short demo note before starting the next. Ask Milan before changing any decision in the Brief.

**Rules for Claude Code**

- Native only: Swift 6, SwiftUI for views, AppKit where SwiftUI cannot reach (panels, window levels, menu bar, global events). No Electron, no web views.
- One feature per branch and pull request; keep `main` always buildable.
- Every module behind a protocol so the scroll engine and voice tracker can be unit-tested without a microphone or a window.
- No network calls except Sparkle update checks and licence activation.
- Keep a `CHANGELOG.md` and a `docs/DECISIONS.md` log for anything decided during the build.
- When a platform API behaves differently than this plan says, stop, write down what you observed, and ask.

**Stack and targets**

| Item | Choice |
| --- | --- |
| Minimum macOS | 14 Sonoma; voice tracking uses `SpeechAnalyzer` on macOS 26+, `SFSpeechRecognizer` (on-device) on 14–15 |
| Hardware | Apple Silicon and Intel |
| Xcode / Swift | Latest stable Xcode, Swift 6 language mode |
| Packages (SPM) | Sparkle (updates), KeyboardShortcuts (global hotkeys, no Accessibility permission) |
| Licensing | Same licence-key provider as FileCaddy: Milan to confirm the provider and API keys |
| Tests | XCTest / Swift Testing for logic; a manual capture-matrix checklist for windows |

**Repo layout**

```
Eyeline/
  App/                  EyelineApp.swift, AppDelegate, menu bar item, onboarding
  Overlay/              NotchPanel (NSPanel), NotchGeometry, OverlayView + states
  ScrollEngine/         Cursor, modes (voice, speed, manual, slides), animation
  Voice/                AudioCapture, VAD, SpeechProvider (26+ / legacy), Aligner, Tokenizer
  Presenter/            KeynoteBridge, PowerPointBridge, SlidePoller, CueCards
  Library/              ScriptStore (Markdown files), Importers, Search
  Editor/               Main window: sidebar, editor, inspector
  Settings/             SettingsStore (UserDefaults), Hotkeys
  Licensing/            LicenseManager, activation UI
  DesignSystem/         Glass materials, colours, type, controls
  Resources/            Assets, sample scripts
EyelineTests/           Tokenizer, Aligner, ScrollEngine, ScriptStore tests
docs/                   DECISIONS.md, CAPTURE_MATRIX.md, RELEASE.md
```

## Architecture

Every input feeds one scroll engine, which owns the only cursor; only the notch overlay draws it. This keeps voice, hotkeys and slides from fighting over position.

```mermaid
flowchart LR
  Mic[Microphone<br/>AVAudioEngine tap] --> Voice[Voice tracker<br/>VAD + speech + aligner]
  Library[Script library<br/>Markdown files] -->|tokens| Engine
  Voice -->|word index| Engine((Scroll engine))
  Hotkeys[Hotkeys and clicker] -->|commands| Engine
  Slides[Keynote / PowerPoint] -->|Apple Events| Presenter[Presenter bridge] -->|slide notes| Engine
  Engine -->|view state| Overlay[Notch overlay<br/>NSPanel + SwiftUI]
  Display[Display monitor<br/>notch geometry] --> Overlay
  Settings[Settings store] --> Engine
  Settings --> Overlay
```

**State ownership**

- `ScrollEngine` is an `@Observable` model, isolated to the main actor: current script, cursor (word index), mode, play state, elapsed time.
- `VoiceTracker` publishes `WordMatch(index, confidence)` and `SpeechActivity(speaking | silent)` events; it never moves the cursor itself.
- `PresenterBridge` publishes `SlideChanged(index, notes)`; in Slides mode the engine swaps the visible script to that slide’s notes.
- `NotchOverlay` is a pure view of `ScrollEngine` state plus `NotchGeometry` and `Settings`.
- `ScriptStore` loads and saves files; the engine receives an immutable tokenised `Script`.

## Design system

The look is Apple’s Liquid Glass as of macOS 27, and the reference mockups are on the [Eyeline UI directions canvas](https://claude.ai/artifact/PP5xoirKNWyPCqPG5QBiG8), page “Liquid Glass (27)”. Build it with native materials and controls, not hand-drawn imitations: the system then gives the right look on each macOS version and respects Reduce Transparency and Increase Contrast.

**Materials**

- macOS 26+: SwiftUI `glassEffect` (and `GlassEffectContainer` for the collapsed ears) on the overlay, toolbar capsules and inspector card.
- macOS 14–15: fall back to `.ultraThinMaterial` / `NSVisualEffectView` with a 1 pt white inner stroke at 50% opacity.
- A “Glass” setting from Clear to Tinted (0–100, default 35) adds a tint layer under the text: light mode white at 22% + 60% × value, dark mode `#141622` at 20% + 60% × value. This guarantees legibility over any wallpaper.
- Native controls everywhere in the app window: `Toggle` (switch), `Slider`, `Picker(.segmented)`, `List` sidebar, `.toolbar`. Do not restyle them.

**Colour tokens**

| Token | Light | Dark | Use |
| --- | --- | --- | --- |
| `textPrimary` | #1B1206 | #F5F6FA | Current line |
| `textSoft` | primary at 78% | primary at 80% | Upcoming line |
| `textDim` | primary at 55% | primary at 50% | Line already read |
| `accent` | #8F4300 (text), #C2600A (fills) | #AFC2FF (text), #5C78F0 (fills) | Current word, progress, Go live |
| `wordCapsule` | white at 78% | white at 14% | Capsule behind the current word |
| `track` | primary at 14% | white at 18% | Progress track, ring background |
| `live` | #34C759 | #34C759 | Switches on, “sharing” state |

The user picks the current-word highlight from Amber, Blue, Mint or Pink; amber is the light default and blue the dark default.

**Type**

SF Pro (system font). Overlay: read line 17 pt regular, current line 21 pt semibold, upcoming 17 pt; the user can scale all three together from 14 to 48 pt. Tabular numerals for timers. App: system sizes (body 13 pt, editor 16 pt with 27 pt line height).

**Notch overlay states** (points, at default size)

| State | Shape | Contents |
| --- | --- | --- |
| Idle | Hidden; menu bar icon only | — |
| Countdown | 76 pt glass circle, 40 pt below the notch | 3, 2, 1 at 34 pt |
| Reading | 520 pt wide sheet hanging from the notch, bottom radius 34, top band 32 pt high | Left ear: progress ring + “Listening”. Right ear: time left. Then read / current / upcoming lines centred, current word in a capsule, 5 pt progress bar |
| Paused | Same sheet, text dimmed to `textDim` | Capsule: “Paused · waiting for your voice” |
| Collapsed | Glass ears 240 × 32 pt around the notch, bottom radius 16 | Progress ring left, time left right |

All transitions are spring morphs from the notch shape (response 0.45, damping 0.85). With Reduce Motion on, cross-fade instead.

**App window**

- Edge-to-edge glass sidebar, 250 pt: search, Library (All, Recent, Favourites), Scripts list, “Keynote connected” status at the bottom.
- Toolbar: script title and length on the left; segmented Voice / Speed / Manual / Slides in the centre; Share and a tinted prominent “Go live” button on the right.
- Editor in the centre: plain text with `#` section headings and `[pause]` chips.
- Inspector card on the right, 290 pt, radius 24: Glass (Clear–Tinted), Text size, Highlight colour, switches for 3-second countdown, Pause on hover, Hide from screen sharing, Mirror text, and the hotkey summary.

## Module specs

### 1. Notch overlay

- `NotchPanel`: an `NSPanel` with `.borderless` and `.nonactivatingPanel`, `isFloatingPanel = true`, `hidesOnDeactivate = false`, level above the menu bar and fullscreen apps, collection behaviour `.canJoinAllSpaces`, `.fullScreenAuxiliary`, `.stationary`, `.ignoresCycle`. It must never take focus from Zoom, Keynote or the recorder.
- `sharingType = .none` always (see Capture hiding below for its limits).
- Mouse: click-through by default (`ignoresMouseEvents = true`) except a hover zone over the notch ears, tracked with a global mouse monitor, which pauses scrolling.
- `NotchGeometry`: read `safeAreaInsets.top` and `auxiliaryTopLeftArea` / `auxiliaryTopRightArea` from `NSScreen`; the gap between the two is the notch. No notch: draw a black 190 × 32 pt fake notch at top centre. External display: the panel is draggable and remembers its position per display.
- Re-layout on `didChangeScreenParametersNotification`, lid open or close, and Space changes. Pause and collapse on screen lock and display sleep.

### 2. Scroll engine

- Modes: **Voice** (default), **Speed** (words per minute, default 140, ±10 per hotkey press), **Manual** (arrow keys and trackpad move one line), **Slides** (shows the current slide’s notes; advances with the deck).
- The current word sits on a fixed reading line, the second line of the panel. Movement is a spring animation to the target line, never a jump.
- Exposes `play`, `pause`, `restart`, `back(line)`, `forward(line)`, `jump(toWord:)`, `setMode`, and read-only `progress`, `elapsed`, `remaining`.
- Remaining time = words left ÷ the speaker’s measured words per minute over the last 30 s, falling back to the setting.

### 3. Voice tracker

- `AudioCapture`: an `AVAudioEngine` input tap. Shares the microphone with call apps and never changes the system input device. The microphone is chosen in Settings.
- `VAD`: energy-based voice-activity detection with hysteresis. Speaking starts after 150 ms above the threshold; silence after 600 ms below it. Silence pauses the engine; speech resumes it.
- `SpeechProvider` protocol, two implementations: `SpeechAnalyzerProvider` (macOS 26+, `SpeechTranscriber`) and `LegacySpeechProvider` (`SFSpeechRecognizer` with `requiresOnDeviceRecognition = true`). Restart the recognition session on errors and finals without losing the cursor. If on-device recognition is unavailable for the chosen language, disable Voice mode and say why.
- `Tokenizer`: lowercase, strip punctuation, expand numbers and symbols (“25%” → “twenty five percent”), split contractions consistently; each token keeps its character range for highlighting. `[pause]` markers and `#` headings are skipped.
- `Aligner`: match the last 4–8 recognised words against a window from 10 words behind to 60 words ahead of the cursor. Score each word with normalised edit distance plus a sound-alike key (Double Metaphone). Emit a match only above a confidence threshold. Forward jumps of up to 60 words are allowed; backward moves need at least 6 matched words in a row. Partial results may move the highlight forward but never backwards.
- Ad-lib handling: speaking with no confident match for 3 s → hold position and show the “Listening” state; resume on the next match.

### 4. Presenter bridge

- Keynote: during a slideshow, read the current slide number and its presenter notes through Apple Events. PowerPoint: read the slide-show view’s current slide index and its notes page text.
- Poll every 250 ms only while a slideshow is running; stop polling otherwise.
- Needs the `com.apple.security.automation.apple-events` entitlement and an `NSAppleEventsUsageDescription`; ask for Automation permission on first use of Slides mode only.
- Cue cards: a script split by `---` lines becomes cards; next and previous by hotkey, presentation clicker (Page Up / Page Down) or slide change.

### 5. Script library

- Scripts are plain Markdown files in `~/Library/Application Support/Eyeline/Scripts/`, with folders as subfolders and a small JSON index for favourites and last-opened dates. “Show in Finder” opens the folder.
- Syntax: `# Heading` = section marker, `**bold**` shown bold, `[pause]` = a visible beat skipped by the matcher, `---` = cue-card break.
- Import by paste, drag and drop or Open: .txt, .md, .rtf, .docx (via `NSAttributedString`), .pdf (via PDFKit); formatting flattens to the syntax above.
- Each script shows its word count and estimated read time at 140 wpm.

### 6. Hotkeys

Use KeyboardShortcuts with these editable defaults: Start / pause ⌃⌥Space, Show / hide ⌃⌥P, Back a line ⌃⌥↑, Forward a line ⌃⌥↓, Slower ⌃⌥−, Faster ⌃⌥=, Previous / next card ⌃⌥← / ⌃⌥→, Switch mode ⌃⌥M, Restart ⌃⌥R. Check for clashes with Zoom, Meet, Teams and Keynote defaults.

### 7. Settings

Stored in `UserDefaults` via a typed `SettingsStore`: appearance (System / Light / Dark), glass (0–100), text size, panel width, line spacing, highlight colour, default mode, words per minute, reading-line position, countdown on or off, pause on hover, mirror text, microphone, recognition language, panel position per external display, launch at login (`SMAppService`), hide Dock icon.

### 8. Capture hiding

- Set `sharingType = .none` on the panel; it still works for some capture paths. Do not promise more than the capture matrix verifies.
- Onboarding tip and Help page: “Share a window, not your whole screen”. Sharing a single window or app should leave the overlay out; confirm this per app in the capture matrix.
- **Quick hide**: ⌃⌥P collapses the overlay to the notch instantly; it keeps tracking.
- No private APIs. Phase 0 decides whether anything more is possible.

### 9. Onboarding

Four screens on first launch: (1) what Eyeline does, (2) microphone permission with the reason, (3) read a 40-word sample script so the user sees voice-follow work, (4) hotkeys and the screen-sharing tip. Skippable; reopenable from Help.

### 10. Licensing

One-time licence with device activation: Personal 2 Macs, Plus 4, Team 6. No trial: the app asks for a licence key on first launch after onboarding, with a link to buy. Deactivate a Mac from Settings. Allow 14 days offline before re-validating. Provider: same as FileCaddy (Milan to confirm).

## Phased build plan

Six phases over about six weeks. Each phase ends with its acceptance criteria met, a tagged build and a two-line demo note for Milan.

### Phase 0 — Spike and capture test (week 1)

- [ ] Create the Xcode project, repo layout, SPM packages, signing team and hardened runtime.
- [ ] Prototype `NotchPanel` with `sharingType = .none`, placed by `NotchGeometry`, showing static text.
- [ ] Fill in `docs/CAPTURE_MATRIX.md` (Testing section) on macOS 14, 15 and 26/27: for each app, full-screen share and window share, hidden or visible.
- [ ] Prototype both `SpeechProvider`s, printing recognised words with timestamps.
- [ ] Prototype `Tokenizer` + `Aligner` against a recorded test reading of the 300-word script.
- [ ] Write a decision note: what Eyeline can honestly claim about screen sharing, and whether a fallback is needed.

**Done when:** the matrix is complete, the panel sits correctly on a notch Mac, a non-notch Mac and an external display, and the aligner follows the recorded reading.

### Phase 1 — Overlay and scroll engine (week 2)

- [ ] `ScrollEngine` with Speed and Manual modes, reading line, spring scrolling and unit tests.
- [ ] All five overlay states with Liquid Glass materials, both appearances, the Glass setting and morph animations.
- [ ] Hover-to-pause zone, click-through elsewhere, quick hide.
- [ ] Global hotkeys with defaults; menu bar item with Start, Show/Hide, Open Eyeline, Quit.
- [ ] Basic `SettingsStore`.

**Done when:** a pasted script reads smoothly at 140 wpm over fullscreen Zoom and Keynote without stealing focus, and every hotkey works while another app is frontmost.

### Phase 2 — Voice tracking (week 3)

- [ ] `AudioCapture`, `VAD`, both providers behind the protocol, session restarts.
- [ ] Full `Tokenizer` and `Aligner` rules with unit tests for ad-lib, skip ahead, go back, repeated phrases and numbers.
- [ ] Current-word capsule highlight; Listening and Paused states driven by voice.
- [ ] Measured words per minute and time remaining.

**Done when:** the voice-tracking quality bar in Testing passes for three accents (Indian, US and UK English).

### Phase 3 — App window, library and presenter mode (week 4)

- [ ] Main window: glass sidebar, toolbar, editor, inspector, as in the Design system section.
- [ ] `ScriptStore` with folders, search, favourites, import of .txt, .md, .rtf, .docx, .pdf.
- [ ] Presenter bridge for Keynote and PowerPoint, Slides mode and the Automation permission flow.
- [ ] Cue cards with hotkeys and clicker support.

**Done when:** a Keynote deck with presenter notes drives the overlay slide by slide in a live slideshow, and the same works in PowerPoint.

### Phase 4 — Onboarding, licensing and polish (week 5)

- [ ] Onboarding (four screens) and Help page with the screen-sharing tip.
- [ ] Licensing: key entry, activation, device limits, deactivation, offline grace.
- [ ] Sparkle with an appcast; launch at login; Dock icon setting.
- [ ] Accessibility: VoiceOver labels, Reduce Motion, Reduce Transparency, Increase Contrast.
- [ ] Meet the performance budget; ship a private beta build to 20 creators.

**Done when:** a fresh Mac goes from download to the first voice-followed read in under 2 minutes, and the budget in Testing holds.

### Phase 5 — Beta fixes and release (week 6)

- [ ] Fix beta issues ranked by how often they block a recording.
- [ ] Final capture matrix run on the release build; publish the verified “works with” list.
- [ ] Signed, notarised, stapled DMG; appcast live; release notes.
- [ ] Hand Milan the website assets: screenshots in light and dark, a 15-second screen recording of the notch morph, the verified app list.

## Testing

**Capture matrix** (`docs/CAPTURE_MATRIX.md`): run on macOS 14, 15 and 26/27, in Phase 0 and again on the release build. Record Hidden or Visible for each cell.

| App | Full-screen share | Window / app share |
| --- | --- | --- |
| Zoom |  |  |
| Google Meet (Chrome, Safari, Arc) |  |  |
| Microsoft Teams |  |  |
| Slack huddles |  |  |
| Loom |  |  |
| Screen Studio |  |  |
| CleanShot X recording |  |  |
| QuickTime screen recording |  |  |
| macOS screenshot (⇧⌘ 3 / 4 / 5) |  |  |
| OBS display capture / window capture |  |  |

**Voice-tracking quality bar:** a 300-word test script read aloud with 3 ad-libs, 1 skipped paragraph and 1 restart of a sentence. The cursor never loses its place for more than 2 s, and the highlight trails the spoken word by under 300 ms. Run it with Indian, US and UK English speakers, in a quiet room and with a fan running.

**Unit tests:** `Tokenizer` (numbers, symbols, contractions, `[pause]`, headings), `Aligner` (each behaviour rule, repeated phrases, long scripts of 10,000+ words), `ScrollEngine` (mode switching, back and forward, time remaining), `ScriptStore` (round-trip save, import of each format).

**Performance budget** (M1 MacBook Air, voice tracking on): under 3% average CPU, under 150 MB memory, 120 fps scrolling on ProMotion displays, launch to menu bar in under 1 s.

**Edge cases to test by hand:** lid closed on an external display; display sleep and lock; a fullscreen app on another Space; Stage Manager; switching microphones mid-read; a call app already using the microphone; Low Power Mode; right-to-left text and emoji rendering.

## Release

Document every step in `docs/RELEASE.md` so a release is one script plus two manual checks.

1. Bump the version and build number; update `CHANGELOG.md`.
2. Archive with the Developer ID Application certificate, hardened runtime on, entitlements: microphone (`com.apple.security.device.audio-input`) and Apple Events (`com.apple.security.automation.apple-events`). Not sandboxed.
3. Info.plist usage strings: `NSMicrophoneUsageDescription`, `NSSpeechRecognitionUsageDescription`, `NSAppleEventsUsageDescription`, each one plain sentence on why.
4. Package as a DMG, notarise with `notarytool`, staple, and verify with `spctl`.
5. Sign the update with Sparkle’s EdDSA key, upload the DMG, update the appcast.
6. Manual check 1: install on a clean user account, run onboarding, activate a test licence.
7. Manual check 2: rerun the capture matrix for Zoom, Meet and Loom on the release build.

**Milan provides:** Apple Developer account and team ID, licence-provider keys, the Sparkle private key (kept out of the repo), the download and appcast hosting location, and the domain for the website.

## Prompts for Claude Code

Export this doc as Markdown, save it in the repo as `docs/PLAN.md`, and add a short `CLAUDE.md` that points to it. Then paste one prompt per phase.

**Kick-off**

```
Read docs/PLAN.md fully. It is the source of truth for Eyeline. Summarise the plan back to me in 10 lines, list anything unclear or anything you think is technically wrong, then wait for my go before writing code.
```

**Phase 0**

```
Do Phase 0 from docs/PLAN.md. Set up the project and repo layout, build the NotchPanel prototype and the speech + aligner prototypes, and create docs/CAPTURE_MATRIX.md with the table from the Testing section ready for me to fill. Give me a step-by-step checklist for running the capture tests myself. Finish with a decision note in docs/DECISIONS.md.
```

**Phases 1–5**

```
Phase <N> from docs/PLAN.md. Work through its checklist in order, one branch per item, with tests where the plan lists them. Stop when the phase's "Done when" criteria are met and give me a short demo note: what to run, what I should see, and anything you could not do.
```

**When something breaks the plan**

```
Stop. Write in docs/DECISIONS.md what you observed, the options, and your recommendation. Do not change a decision from the Brief without my answer.
```

## Sources

- [Apple Developer Forums: window with sharing state None still captured by ScreenCaptureKit on macOS 15.4+](https://developer.apple.com/forums/thread/792152)
- [Apple Developer Forums: sharingType none no longer excluding windows from ScreenCaptureKit, tested on macOS 26.3.1](https://developer.apple.com/forums/thread/859592)
- [MacRumors: How Liquid Glass is changing in iOS 27](https://macrumors.com/2026/06/10/how-liquid-glass-is-changing-in-ios-27)
- [9to5Mac: macOS 27 Golden Gate design changes](https://9to5mac.com/2026/06/09/macos-27-golden-gate-includes-these-changes-that-tahoe-critics-will-appreciate/)
