# Produchive Release Notes

---

## Produchive v3.3.4

Dashboard and Insights now calculate productivity ratings from the same tracked-time breakdown, with improved recognition of goal-related work and browser distractions.

### Productivity Ratings & Insights

- **One scoring formula.** Productive time gets full credit, neutral time gets half credit, and distracting time gets zero credit. The rating and verdict use the same totals shown in the report, including activity outside the AI summary.
- **More accurate browser classification.** Unfamiliar sites start out neutral, and goal matches can identify work in tabs the app would otherwise treat as ambiguous. A work tab about steam turbines can match a maintenance goal, while a YouTube reaction video no longer gets study credit just because its title includes “React.”
- **AI coaching.** AI can help classify ambiguous activity and suggest next steps. The app calculates the rating from tracked time and keeps established classifications for known work and distractions.
- **Existing reports.** Select **Regenerate** in Insights to apply the updated scoring to a previous day or week with recorded activity.

---

## Produchive v3.3.3

Productivity Modes release: added customizable Focus, Relax, Deep Work, Study, Meeting, and Creative Flow modes with one-click distracting app blocking, local-first storage, optional auto-relax session timers, and a refreshed glassmorphic UI.

### Productivity Modes & App Blocking
- **Homepage Modes Shortcut**: Added a `Modes` button on the Dashboard showing the active mode status and jumping directly to the `Modes` tab in Analytics.
- **Built-in & Custom Modes**: Added **Focus Mode** (blocks distracting apps), **Relax Mode** (immediately restores all hidden apps), plus suggested presets (**Deep Work**, **Study Mode**, **Meeting Mode**, **Creative Flow**) and support for creating custom modes.
- **Batch OS App Blocking & Safeguards**: Added atomic batch blocking/unblocking in the main process with protected system-app safeguards (preventing accidental self-lockout or OS disruption) and safer AppleScript handling.
- **Optional Auto-Relax Timer**: Added `Manual`, `25m`, `50m`, and `90m` session timers that automatically switch back to Relax Mode and unlock all apps when finished.

### Local-First Persistence & Design System
- **Local Storage**: Modes, per-mode distracting app lists, custom presets, and switch history are saved locally on the user's device in `userData/db.json` with quick access to the local data folder.
- **Design Alignment**: Added `DESIGN.md` documenting Produchive's Midnight Sakura Glass and Warm Parchment design system, and built the Modes master–detail workspace to match the app's translucent glass aesthetic.

### Validation
- **Modes Test Suite**: Added unit and integration tests covering built-in modes, protected system-app filtering, macOS process aliases, batch AppleScript blocking, target activity resolution, auto-relax timers, local hydration, and custom mode creation.

### Community Shoutout
- **Special Thanks to Josue**: A huge thank you to **Josue** for sharing valuable feedback and proposing the idea behind **Modes** — your suggestion directly inspired this release and helped make Produchive better for everyone.
- **Got a Feature Idea?**: Community feedback shapes what gets built next in Produchive. If you have an idea, suggestion, or request for a future release, share it here: [Suggest a Feature / Give Feedback](https://forms.gle/z9tUqZpfrDA8C3Di8).

---

## Produchive v3.3.2

Onboarding and feedback polish release: added a guided tour overlay for the app and page-level help, plus a store-review prompt that appears only after meaningful real-world use on Microsoft Store installs.

### Guided Tour & Help
- **App Tour Overlay**: A step-by-step onboarding flow now highlights the key parts of Produchive, including the sidebar, monitoring flow, routine planner, focus rooms, AI insights, and help menu.
- **Page-Level Help**: The bottom-bar Help menu can replay a tour for the current page, so new and returning users can quickly re-learn the interface without leaving their workflow.
- **Accessibility & Flow**: The overlay waits for targets to appear, adapts if a page changes, preserves focus, and gracefully skips missing UI elements while remaining keyboard-friendly.

### Store Review Prompt
- **Review Timing Guardrails**: Microsoft Store installs now surface a review request only after genuine focus use or a few days of active usage, with snooze and opt-out handling to avoid nagging.
- **Quality Feedback Loop**: Users can rate the app or postpone the prompt without being re-triggered repeatedly, keeping the store experience respectful and low-friction.

### Compatibility & Validation
- **Tour Logic Coverage**: Added automated tests for tour progression and feature gating, ensuring the onboarding flow stays in sync with app versioning.
- **Review Prompt Logic**: Added validation for the qualifying-use thresholds and snooze behavior so the prompt appears at the right time and never loops unnecessarily.

---

## Produchive v3.3.1

Wardrobe expansion and polish release: fixed fabric patterns, rebuilt outfits with arms and sleeves, a gender option, 30+ new wardrobe items including accessories and pet companions, free character basics for everyone, a redesigned Wardrobe, and new ways to find it from the focus-room flow.

> **Requires the matching `produchive-backend` update.** The server validates character looks; older servers reject the new items and the free basics. Deploy the backend before releasing this build.

### Wardrobe Fixes
- **Fabric Patterns Now Render**: Stripes, dots, stars and checks showed as a plain white outfit, because materials weren't rebuilt when a pattern texture was added. Patterns now appear on every outfit, with sharper prints that keep the same size on the body, skirts and sleeves.
- **Clean Dress Rendering**: Removed the dark speckles that showed through the dress skirt, and prints on skirts now face the right way up.

### Redesigned Outfits & Characters
- **Arms & Sleeves**: Characters now have stubby arms with mitten hands, dressed in short, puff, long or wide kimono sleeves to match the outfit.
- **Rebuilt Outfits**: Every original outfit has a distinct shape. Classic (tee and trousers), Hoodie (hood, front pocket, drawstrings), Dress (bell skirt, lace hem, bow, round collar), Kimono (crossed collar, obi with bow), Overalls (bib, straps, gold buttons) and Cardigan (open front, button bands).
- **Gender Option**: New free choice of Feminine, Masculine or Neutral, adding eyelashes or eyebrows and slightly different proportions. Neutral is the default, so existing characters don't change, and every item stays available to everyone.

### New Wardrobe Items
- **Outfits**: Sailor, Pinafore, Tutu, Puffer and Sweater.
- **Headwear**: Bow, Bunny ears, Bear ears, Beret, Crown, Halo, Party hat, Frog hat and Star clips.
- **Hairstyles**: Pigtails and Ponytail.
- **Patterns**: Hearts and Flowers.
- **Accessories (new category)**: Scarf, Bow tie, Necklace, Backpack, Fairy wings (they flutter), Heart balloon and Cape.
- **Companions (new category)**: A little Cat, Bunny, Chick, Frog, Puppy or Panda that sits beside your character in every room and on the Wardrobe preview, in any colour.

### Free Character Basics
- **Customise Without Premium**: Free members can now wear the Hoodie, Beanie, Cap, Glasses and Scarf, and pick any palette colour for outfits, hats and accessories. Other items, patterns, companions and custom colours stay Premium.
- **One Shared Rule**: The app and the server decide what's free with the same check (`isFreeChoice`), so the Wardrobe, saving and what others see in rooms always agree.

### Redesigned Wardrobe
- **Tabbed Layout**: Body, Outfit, Hats & extras and Companion tabs replace the long single scroll, with a gold dot on any tab where you're trying on Premium items.
- **Picture Tiles**: Items show as tiles with a gold lock only on Premium items; patterns preview as fabric swatches in your current colours.
- **Character Stage**: Your character on a lit platform with a **Surprise me** button for a random look. Escape closes the Wardrobe, and keyboard focus is visible throughout.

### Finding the Wardrobe
- **"Make it yours" Card**: The focus-mode lobby, the room picker and the community lobby show your character standing on a card, with a button straight into the Wardrobe.
- **In-Room Wardrobe Button**: Every room's top bar has a Wardrobe button, with a one-time hint the first time you're in a room.

### Server & Tests
- **Backend**: Validates the new fields (`gender`, `accessory`, `pet` and their colours) and gives ambient studiers in community rooms a mix of genders.
- **Test Coverage**: 1194 passing tests across 84 test files, including new tests for the gender option, accessories, companions and free basics.

---

## Produchive v3.3.0

Major feature release introducing 3D focus environments with ambient weather effects, character avatar customization and wardrobe system, Microsoft Store MSIX packaging support, Google Data Policy compliance, and community lobby integration.

### 3D Focus Rooms & Ambient Environments
- **Immersive 3D Study Spaces**: Six new three-dimensional focus rooms built with Three.js and React Three Fiber: Greenhouse, Lakeside, Mountain Lodge, Observatory, Tea Garden, and Waterfall Cafe.
- **Dynamic Weather System**: Added real-time atmospheric particle and precipitation effects (rain, snow, ambient particles) to study environments.
- **Community Lobby & Study Spaces**: Live room presence, active participant counters, shared study timers, and room selection interface.

### Character Customization & Wardrobe
- **3D Modular Avatar Engine**: Customizable 3D character avatars with swappable components including skin tones, hair styles, hair colors, outfits, and accessories.
- **Interactive Wardrobe Modal**: Real-time 3D avatar preview with instant customization controls and state persistence.
- **Account Badge Component**: Accessible user profile badge with initial/avatar display, screen-reader support, and Premium membership indicators.

### Microsoft Store (MSIX) Packaging
- **Native MSIX Builds**: Added `@electron-forge/maker-msix` integration with automated build scripts (`make:store`, `make:store:sideload`) and high-DPI Store assets.
- **Windows Startup Task**: Native UWP startup task integration for toggleable launch-on-boot without registry modification.
- **Store-Aware Auto-Updater**: Automatic updater suppression on Microsoft Store builds to delegate update lifecycle to the Windows Store.
- **Custom Protocol Handling**: Registered `produchive://` URI scheme within the MSIX package manifest.
- **CI/CD Pipeline**: GitHub Actions workflow for automated Microsoft Store artifact generation.

### Google Data Policy & Verification Compliance
- **Calendar Event Source Tagging**: Explicit source classification for synced Google Calendar entries to preserve data provenance.
- **Privacy & Isolation Controls**: Client-side enforcement ensuring Google user data remains isolated locally and never leaks into third-party AI prompts without user consent.
- **OAuth Documentation**: Complete compliance documentation and verification verification guides for Google OAuth review.

### Architecture & Test Coverage
- **API Contracts & Sync**: Extended centralized API contracts (`src/renderer/lib/api-contract.ts`) with character look and community room definitions.
- **Expanded Test Suite**: Added comprehensive test suites across 26 test files (334 passing tests) covering character appearance, community rooms, sync engine, account badges, Google data policy, and MSIX store integration.

---

## Produchive v3.2.1

Patch release that keeps the app friendly while the sign-in server is offline.

### Server Nap Fallback
- **Graceful Backend Outage Handling**: Sign-in, account settings, Premium upgrades and multiplayer study rooms now check the backend first. If it's down, the app opens the "server is napping" page on produchive.com instead of showing an error.
- **Website Links Work Without the Backend**: FAQ, Contact and other website links open produchive.com directly while the backend is offline, instead of failing on the auth redirect.
- **Manual Override**: `VITE_SERVER_STATUS` (`on` | `off` | `auto`, default `auto`) forces the behaviour at build time.

---

## Produchive v3.2.0

Feature and intelligence release introducing custom external AI model integration, intelligent human-day routine scheduling (`layoutHumanDay`), a gamified virtual companion with Catfood rewards, an animated Sakura blossom environment, and redesigned productivity insights.

### External AI Model Integration & Flexible LLM Providers
- **Custom Model Provider Support**: Connect external LLM providers (OpenAI-compatible endpoints, local Ollama instances, custom API gateways) alongside on-device WebGPU models.
- **Dedicated External Model Panel**: Configure API keys, base URLs, model identifiers, temperature, and token parameters with in-app connectivity testing and latency checks.
- **Secure Main Process Proxying**: IPC pipeline proxies external AI requests through the Electron main process, eliminating browser CORS limitations and protecting API secrets.

### Smart Scheduling & Human Day Layout Engine
- **Circadian-Aware `layoutHumanDay` Algorithm**: Intelligently schedules tasks, routines, and habits based on human energy curves, deep-work focus windows, and natural rest buffers.
- **Anti-Stacking & Conflict Prevention**: Prevents unfeasible task compression and overlapping schedules, adapting dynamic durations based on priority and routine cadence.
- **Bidirectional Calendar & Routine Sync**: Seamlessly organizes day planner views with instant schedule realignment.

### Gamified Virtual Companion & Catfood Currency
- **Virtual Companion Mechanics**: Earn virtual "Catfood" currency by completing scheduled routines, maintaining deep-work sessions, and hitting daily focus milestones.
- **Interactive Peekaboo Cat**: Feed your desktop companion, level up your pet, track feeding history, and receive celebratory reactions for productivity streaks.
- **Cross-Device Ledger Synchronization**: Catfood transactions and balances merge seamlessly across devices via AES-256-GCM encrypted backup sync without double-spend or ledger conflicts.
- **Sakura Blossom Environment**: Added animated cherry blossom background (`SakuraTree`) for a calming, focused workspace atmosphere.

### Redesigned Productivity Insights & Telemetry
- **Modular Insights Timeline**: Replaced monolithic historical reports with interactive `InsightsDayPicker` and `InsightsTimeBreakdown` visualizers.
- **Direct-Address Productivity Judge**: Rewrote AI judge prompts and feedback to address the user directly ("you") with clear, actionable coaching tips and domain-only web formatting.
- **Robust Offline Heuristics**: Automatic fallback to rule-based productivity scoring and tips when offline or under constrained WebGPU/GPU memory.

### Developer Experience & Performance Diagnostics
- **Runtime Performance Stats**: Added `perfStats` telemetry instrumentation for IPC, window queries, and renderer responsiveness.
- **Bundle Analyzer Script**: Added `scripts/bundle-report.mjs` to track and prevent bundle bloat across releases.

---

## Produchive v3.1.0

Feature release introducing encrypted multi-device sync, zero-knowledge local & cloud-folder backup (AES-256-GCM), native Finder and File Explorer reveal integration, and a streamlined modal UI.

### Encrypted Multi-Device Sync & Local Backup
- **Zero-Knowledge AES-256-GCM Encryption**: Client-side encryption derived via PBKDF2 (SHA-256, 100,000 iterations). Raw task, routine, and goal data never leaves the device unencrypted.
- **Privacy-First Local Sync Architecture**: Replaced direct Google Drive OAuth API dependency with local folder sync, eliminating third-party API scope requirements, sensitive data permissions, and cloud provider verification bottlenecks.
- **Universal Cloud Folder Compatibility**: Directly save and read `.enc` backup files via local Google Drive, Dropbox, iCloud Drive, or USB flash drives for automatic, secure cross-device synchronization.

### Native File Manager Integration
- **Direct File Reveal**: Added `showItemInFolder` IPC handler via Electron shell to open Finder (macOS) or File Explorer (Windows) with the generated `.enc` backup file immediately selected.
- **Live Sync Directory Telemetry**: Real-time status indicator showing file readiness, human-readable file size (e.g. `20.3 KB`), and 1-click folder opening.

### Streamlined UI & Text Decluttering
- **21st-Century Minimalist Design**: Eliminated dense explanatory paragraphs and raw filesystem path dumps in favor of clean status chips and subtle badge rows.
- **Refined Key Management**: Monospace key input with 1-click secure generation, copy feedback, reveal toggle, and device name tagging.
- **Conflict Strategy Controls**: Safe merge and overwrite options under collapsible advanced settings.

---

## Produchive v3.0.34

Performance and optimization release resolving laptop battery drainage by eliminating unthrottled background rendering, continuous child process spawning, and unoptimized polling loops.

### Laptop Battery Drainage Optimization

#### Root Causes Identified
- **Unthrottled Background Chromium Rendering**: `BrowserWindow` was configured with `backgroundThrottling: false`, which forced Chromium to run JS timers, animations, and GPU compositing at full frame rates even when the application was minimized or covered by other windows.
- **Aggressive 200ms Subprocess Loop for App Blocking**: Block mode enforcement used a 200ms interval that blindly invoked child shell processes (`osascript` on macOS, PowerShell on Windows) for every blocked application, spawning 5–15 processes per second and preventing CPU cores from entering low-power sleep states (C-states).
- **Fixed 1-Second Native Window Polling**: Active window detection queried native APIs/binaries every 1000ms regardless of whether the laptop was connected to AC or running on battery, continuing queries even when the user was idle or away from the computer.
- **Missing System Sleep & Lock Lifecycle Integration**: The application lacked Electron `powerMonitor` event hooks, causing background window polling and block enforcement routines to continue running when the laptop lid was closed, system suspended, or screen locked.
- **Repetitive DOM & Storage Polling in Renderer**: A 2000ms `setInterval` in the renderer continuously parsed `localStorage` and traversed the DOM to clean up legacy notification artifacts.

#### How It Was Fixed
- **Enabled Chromium Background Throttling**: Configured `backgroundThrottling: true` in `webPreferences`, allowing Chromium to throttle background execution, timers, and compositor work when the app is hidden or minimized.
- **Power-Aware Adaptive Window Polling**: Replaced fixed 1-second polling with dynamic intervals based on system power and idle states:
  - **AC Power**: 1000ms (fluid, real-time window tracking).
  - **Battery Power**: 2000ms (50% reduction in CPU wakeups with imperceptible impact on usage stats).
  - **User Idle (> 1 min)**: 5000ms.
  - **Deep Idle (> 5 mins)**: 10000ms.
  - Dynamically calculates activity duration via real timestamp deltas (`now - lastPollTimestamp`), preserving 100% statistical accuracy regardless of poll interval.
- **Electron `powerMonitor` Lifecycle Hooks**: Added listeners for `suspend`, `resume`, `lock-screen`, and `unlock-screen` to immediately pause native queries when the laptop lid closes or screen locks, and cleanly resume upon wake.
- **Single-Query Frontmost Block Enforcement**: Replaced the 200ms multi-process loop with a lightweight frontmost check that only suppresses applications if a blocked app actually becomes frontmost. Relaxed interval to 600ms on AC and 1200ms on battery with concurrency mutex guards.
- **Event-Driven Renderer Cleanup**: Converted the 2-second legacy cleanup loop into an event listener (`produchive_routine_updated`) paired with a relaxed 60-second fallback timer.

---

## Produchive v3.0.33

Feature and bugfix release adding full 24-hour calendar window support including post-midnight scheduling, along with native Windows taskbar icon fixes.

### 24-Hour Calendar Window & Post-Midnight Scheduling
- **24-Hour Window Mode**: Toggle between standard daytime (`Day (6AM-12AM)`) and full 24-hour (`24 Hours`) views via the calendar toolbar.
- **Post-Midnight Coverage**: Hours 12 AM through 5 AM are now fully accessible for task scheduling, drag-and-drop, and auto-detected activity telemetry.
- **Post-Midnight Notification Banner**: Added an indicator badge and alert banner when in daytime mode if any events are scheduled post-midnight, with 1-click switching to 24h view.
- **Smooth Auto-Scroll & Preference Persistence**: Calendar automatically restores your window preference across sessions and smoothly scrolls to the current hour on initial load.

### Windows Taskbar App Icon Fix
- **Multi-Resolution Icon Asset**: Rebuilt `resources/icon.ico` with all 7 standard Windows resolutions (16x16 up to 256x256) so high-DPI Windows taskbars and Alt+Tab render the true Produchive brand icon.
- **AppUserModelID Cache Isolation**: Fixed `app.setAppUserModelId` to use `process.execPath` in development and `com.produchive.app` in production, preventing development runs from polluting the Windows taskbar icon cache with the default Electron logo.
- **Installer App ID Alignment**: Synchronized `appId` in the NSIS installer configuration with the runtime AppUserModelID.

---

## Produchive v3.0.32

Feature and refinement release introducing a redesigned 2-Step Routine Generator Wizard, real-time AI generation cancellation, and inline schedule tuning.

### 2-Step Routine Generator Wizard
- **Unified 2-Step Workflow**: Replaced nested popup modals with a clean 2-step wizard (`1. Setup` -> `2. Review & Apply`) styled with cohesive solid `#5b5fc7` colors.
- **Structured Setup Controls**: Clear visual separation between nutritional/rest options (`Include:`) and occupation contexts (`Context:`), removing clutter and keeping focus on scheduling preferences.

### Real-Time Generation Cancellation
- **Abort & Interruption Controls**: Added an explicit "Cancel Generation" button, top-right close button, and `Esc` keyboard shortcut to the generation overlay.
- **Engine Interruption**: Interrupted operations cleanly abort WebGPU execution via `AbortController` and `engine.interruptGenerate()`, preventing unwanted algorithmic fallback scheduling or state corruption.

### Inline Prompt Inspection & Schedule Refinement
- **Embedded Prompt Accordion**: Review and edit compiled user prompts and system guidelines directly in Step 2 without navigating away from the schedule preview.
- **1-Click Regenerate**: Update customized instructions and instantly regenerate the routine with the on-device AI model.
- **Inline Duration Pills**: Rapidly adjust block lengths directly in the preview timeline using quick duration pills (15m, 30m, 45m, 1h, 1.5h).
- **Connected Timeline Aesthetic**: Dynamic timeline layout featuring solid category markers and vertical dotted continuity lines.

---

## Produchive v3.0.31 (Hotfix)

Hotfix release resolving an issue where the "Analyze with AI" button failed to trigger analysis from the dashboard.

### Hotfix Details
- **Analyze with AI Fix**: Resolved a bug causing "Analyze with AI" to fail silently when the on-device WebLLM model was still loading or when daily goals were empty.
- **Graceful Fallback**: Added seamless fallback to on-device tab-level heuristics if the local WebGPU model is offline or uninitialized.
- **Tab & Domain Sanitization**: Cleans active browser tabs to clean domain names and distinguishes educational study from entertainment.
- **Sleek Shareable Card**: Redesigned the productivity verdict export with dynamic card height, active model badge, and `produchive.com` branding.

---

## Produchive v3.0.3

A major feature release introducing Double-Click Calendar Scheduling, Direct Time Planning, AI Insights & Focus Telemetry, Automatic Screen Activity Detection, On-Device AI Distraction Nudges, and Study-Triggered Spaced Revision.

### Interactive Calendar & Direct Time Planning
- **Double-Click Quick Create**: Double-click anywhere on empty calendar slots to schedule focus sessions, routines, and breaks with instant 15-minute grid alignment.
- **Direct Time Planning**: Create, edit, and reorganize calendar routines without requiring the automated algorithmic scheduler.
- **Bidirectional Task Synchronization**: Toggling task completion in the task list or goals immediately synchronizes matching calendar blocks, with automatic task backlog integration.

### AI Insights & Productivity Telemetry
- **Visual AI Insights View**: Comprehensive analytics dashboard showing focus score trends, attention fragmentation, and category breakdowns.
- **Distraction Analysis**: Real-time evaluation of foreground app usage against active goals and routines.

### Automatic Screen Activity Detection & Multi-App Grouping
- **Continuous Foreground Tracking**: Tracks window activity in real-time and logs focus blocks with precise session durations.
- **Intelligent Activity Categorization**: Automatically categorizes active apps into Development, Design, Meeting, Writing, Research, and Media breaks.
- **Multi-App Overflow Grouping**: Cleanly aggregates rapid context switches within a time slot with a `+N apps detected` collapse button and breakdown modal.
- **In-App Accuracy Feedback**: In-app rating dialog to submit classification feedback to the developer database for continuous model refinement.

### On-Device AI Distraction Judge & Native Desktop Nudges
- **Local Model Judge**: Evaluates active windows using local WebGPU LLMs against your active goals and scheduled routines.
- **Polite Native Desktop Notifications**: Alerts when off-task for $\ge 60$ seconds with built-in 10-minute cooldown protection to avoid spam.

### Study-Only Pomodoro & Spaced Revision Assistant
- **Study-Triggered Pomodoro**: 25/5 Pomodoro focus and break cycles trigger strictly while in study environments or study apps.
- **Spaced Repetition Topic Check-In**: Automatic reminders for topics unstudied for 4–5 days with 3 interactive actions:
  - `Yes, Revise`: Slots a 25-minute revision block into the calendar and updates study history.
  - `Not Today`: Snoozes reminder for 24 hours.
  - `Never give me reminder for this`: Permanently mutes reminders for the topic.
- **5-Minute Advance Activity Alerts**: Scans schedule and delivers proactive desktop reminders 5 minutes before scheduled calendar blocks begin.

### 3D Virtual Focus Rooms (Three.js)
- **Immersive Sanctuaries**: Classroom, Café, and Library environments with ambient soundscapes and offline NPC companions.
- **Session Auto-Logging**: Completed study sessions ($\ge 30$s) automatically log to your master routine calendar.

---

## Produchive v3.0.2

Initial routine planning foundation, smart schedule auto-balancing, and calendar themes.

### Smart Routine Foundation
- **7-Day Master Visual Calendar**: Visual timeline slots, color-coded categories, and day-by-day circadian rhythm budgeting.
- **Intelligent Auto-Scheduler**: Algorithm-driven weekly planning (`generateWeeklySmartSchedule`) with workload auto-balancing.
- **Calendar Themes**: Added Totoro bus stop theme and customizable background styling.

---

## Produchive v3.0.1

Focus telemetry integration, customizable AI personas, and cross-platform native improvements.

### Real-Time Focus Telemetry and Analytics
- **Context Switch Tracking**: Real-time monitoring of app-switching frequency to quantify attention fragmentation.
- **Daily Focus Score**: Evaluates productive vs unproductive active time.
- **Category Hour Breakdown**: Visual categorization across Development, Design, Writing, Research, and Meetings.

### Custom AI Prompt Editor
- **Prompt Editor Modal**: Users can customize the system prompt used by the local AI Judge to personalize tone, strictness, and evaluation criteria.

### Native Platform and Installer Modernization
- **Node 22 Compatibility**: Migrated native modules to `@napi-ffi` scope (`ffi-napi`, `ref-napi`) for seamless stability.
- **Windows NSIS Installer**: Added standard Windows wizard installer (`setup.exe`) alongside portable `.zip` builds.

---

# Produchive v3.0.0 Release Notes

Welcome to **Produchive v3.0.0**! This is a major release featuring real-time multiplayer focus rooms, premium subscription features, an overhauled navigation sidebar, and significant performance and developer improvements.

---

## Real-Time Multiplayer Focus and Study Rooms

Bring your study group to Produchive! Work together in our newly introduced multiplayer focus environments.

- **Study with Friends (Premium Feature)**: Unlock the ability to create and join shared focus rooms in real time. Generate and copy room codes with one click to easily invite friends.
- **Offline NPCs (Free Feature)**: Prefer studying alone or offline? We have added an identical focus room experience that runs completely offline on your device, featuring virtual NPC companions to keep you motivated.
- **Real-Time Sync**: Fully synchronized timers, study durations, and room states (including play/pause state synchronization) powered by WebSockets.
- **Auto-Reconnect**: Seamless auto-reconnection logic so you never lose your progress during brief network dropouts.
- **Immersive Animations**:
  - **Local Spawn Animation**: Watch your avatar glide into place when you join a room.
  - **Smoke Poof Effect**: Clean visual animations trigger whenever someone joins or leaves a room.

---

## Redesigned Authentication, Login, and Premium Features

We have upgraded our user accounts system to support custom experiences and secure access.

- **Seamless Login & Deep Linking**: Implemented a local authentication server with deep linking support so you can sign in quickly and securely.
- **Premium Visual Branding**: Beautiful new branding highlights premium users across the app.
- **Redesigned Login Modal**: A fresh profile view, easier access to user settings, and session restoration states.
- **Account Protection**: Extra verification steps before modifying settings to keep your account safe.

---

## Apple-Style Glassmorphic Navigation Sidebar

We have overhauled the layout to maximize screen space while keeping the app accessible.

- **Hover-to-Reveal**: The sidebar automatically slides open when you hover near the left edge, and retracts when not in use.
- **Sidebar Pinning**: Want it visible all the time? Simply click the pin button to lock it in place.
- **Premium Glassmorphism**: Sleek, modern styling with glassmorphic background blur and tooltips.

---

## Technical and Developer Improvements

Under-the-hood upgrades to ensure the app is faster, more stable, and easier to build.

- **Native Library Fixes**: Upgraded native dependencies (`ffi-napi`, `ref-napi`) to custom-scoped variants for robust cross-platform execution on both Windows and macOS.
- **Cross-Env Compatibility**: Added `cross-env` support for seamless configuration of environment variables on all developer platforms.
- **QA & Production Configurations**: Clean, centralized base URL routing for QA and production environments.
- **Dependency Patches**: Integrated `patch-package` for reliable building of third-party dependencies.
