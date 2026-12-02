# Changelog

Only implemented changes belong here. Verification/acceptance evidence remains in `STATUS.md`, `RELEASE_GATES.md` and dated QA records.

## 0.3.7 — unreleased hotfix candidate

- Install the Bose setup wizard root before configuring system-bar appearance to correct the window initialization crash reported on Galaxy A56 / One UI 9.0. Advance to code18; no change to provisioning, permissions or distribution channels.

## 0.3.6 — 2026-11-25 (GitHub public release; Play closed-test delivery 2026-11-26)

- Release `versionName=0.3.6` / `versionCode=17` as the [public signed GitHub APK](https://github.com/K-Cosmo/ragutis-remote-for-str/releases/tag/v0.3.6), preserving application ID, original signing identity and speaker/room data format. Incorporates the 0.3.5 distribution-channel and privacy changes for GitHub users. The Play flavor was delivered in closed testing on 2026-11-26 (owner-reported).
- Show the delete icon on newly discovered, unsaved speakers; after confirmation remove the row from the current scan, without altering its network settings or preventing rediscovery on the next scan.
- Set green/red card status after a successful/failed STR endpoint probe even before room assignment. Unknown/probing stays neutral and original-firmware Bose setup stays visually distinct.
- Keep stored endpoint metadata separate from the live verified endpoint when changing/clearing room assignments, so offline devices cannot become online merely by selecting “No room.” Add JVM regression coverage and bilingual strings.

## 0.3.5 — Play closed-test distribution (owner-reported; no GitHub public release)

- Advance `versionName` to `0.3.5` and `versionCode` to `16` for a Google-Play-managed in-place upgrade over public GitHub 0.3.4/code15, without changing the `app.strremote.android` identity.
- Add an explicit DE/EN **Datenschutzhinweise / Privacy policy** action to native About that opens the [public bilingual privacy document](PRIVACY.md) in the external browser. No new Android permissions, SDKs or backend.
- Show a localized failure message when Android cannot launch an external link; blocked WebView navigation stays blocked.
- Add `github`/`play` build flavors with compile-time channel routing on the unchanged app ID: GitHub retains release checks and manual APK-link dialog; Play disables GitHub update checks and offers the Play listing instead. CI compiles/tests/lints both; the signed GitHub APK script only selects the GitHub artifact. Play v0.3.5 has been delivered in the closed test (owner-reported); **no GitHub v0.3.5 public release and no Play public production rollout**.

## 0.3.4 — 2026-11-03 (Ragutis public GitHub release)

- Add manual **Check for updates / Auf Updates prüfen** to About, with visible progress, separate no-new-version and failed-request feedback, and localized DE/EN messages. Manual check bypasses the 24-hour success cache; background automatic check retains its existing best-effort schedule. A newer stable release opens a GitHub Release dialog in the signed production app; debug builds allow status-only checks, never an incompatible production upgrade. There is no automatic installer.
- Release `versionName=0.3.4` / `versionCode=15` from exact signed app source `c68f65f12902e4c484745e004c6af8af87cd85bd` after owner-reported **6/6 signed phone smoke PASS**. The stable [GitHub v0.3.4 release](https://github.com/K-Cosmo/ragutis-remote-for-str/releases/tag/v0.3.4) and original signer preserve in-place installation. Verified public APK SHA-256 `7563764c09fe15f5bfe122a05d37964929cb905f7c1a92bf05e896775a5f17f7`; no Google Play AAB/track publication. Earlier 0.3.3 artifacts unchanged; legacy 0.3.2 redirect issue cannot be repaired retrospectively.
- Add JVM regression tests for failed/current/newer outcomes and identical installed vs published GitHub v0.3.3. Owner reports signed 0.3.4 in-place data, online, immediate retry, offline recovery, DE/EN and STR 6/6 PASS. The *future* positive newer-version notification remains deferred; no Google Play AAB or track release has occurred.

## 0.3.3 — 2026-11-01 (Ragutis public GitHub release)

- Adopt **Ragutis Remote for SoundTouch Reborn** as the full Android product name and **Ragutis STR** for the launcher and compact native toolbar. Surface the full name in About; update DE/EN notices, app update dialogs, model-feedback version labels and both Wi-Fi wizard languages without changing the application ID or original signing key.
- Fix native-to-WebView duplicate safe-area padding by zeroing the system-bar/display-cutout insets handled by the Android root on API 30+, consuming legacy insets on API 26–29, while preserving IME propagation. Remove the 10px private-upstream-DOM header CSS injector and its obsolete assertion test; let STR use normal CSS header spacing.
- Accept future GitHub APKs named `Ragutis-Remote-for-SoundTouch-Reborn-<version>.apk` and retain support for both published legacy naming patterns; update the local signed-release script's future output basename.
- Update the centrally decoded optional-feedback recipient for the owner-provided Ragutis mailbox, shared by native About and SoundTouch model feedback. Preserve the reversible anti-harvesting encoding; no complete recipient literal is committed or secretly sent.
- Replace the plain room `AlertDialog.setItems` list with WLAN-style two-line rounded selection cards, a clearly marked current room, accessible DE/EN row descriptions, a scroll limit, and custom-name prefill/blank-input validation. Preserve stored `RoomPreset` IDs and `RoomAssignment` format.
- Require explicit SoundTouch model selection at the start of Wi-Fi setup: localized selector placeholder replaces the redundant heading, the preparation action stays disabled and model instructions stay hidden until a model is chosen; previous selected models survive legitimate retry/rotation. Indent the model test notice 14dp to align with the selector/card text.
- Improve the bilingual SoundTouch setup model dropdown: SoundTouch 10, SoundTouch 20 III, then Other; remove redundant tested/verified suffixes from selectable names. Keep the verified notice below the dropdown and show a concise unverified notice for Other, without changing setup protocol or saved model IDs.
- Migrate app's canonical GitHub Releases API, release-page, About/source and Issues URLs to **K-Cosmo/ragutis-remote-for-str** following the owner's repository rename. Keep standard HTTPS release-API redirects enabled. The published 0.3.2 cannot be retroactively repaired.
- Published original-signer [GitHub v0.3.3](https://github.com/K-Cosmo/ragutis-remote-for-str/releases/tag/v0.3.3) after separate owner authorization and 7/7 signed in-place upgrade smoke PASS. Annotated tag points to exact signed source `44bc6d0c518c9c0dbb01bf109589f3b5cbd29d65`; public APK SHA-256 `045c5e8e6b521f92c398a3051deffd4b997bad78214b9337e149492e36d2de3f` matches tested original. [Complete QA and release evidence](evidence/qa/2026-11-01-ragutis-0.3.3-signed-qa.md). **Google Play AAB/track has not been published.**

## 0.3.2 — 2026-10-31

- Released `versionName=0.3.2` and `versionCode=13` as signed [GitHub v0.3.2](https://github.com/K-Cosmo/ragutis-remote-for-str/releases/tag/v0.3.2); the existing app identity and stored speakers/rooms remain compatible with in-place upgrades.
- Shorten the Android launcher label to **Remote STR** while keeping **Remote for STR** as project, toolbar and About identity.
- Share one updated project-feedback recipient between WLAN model feedback and the native About link. Decode it at runtime instead of committing a complete mailbox plaintext literal; this is **not** secrecy against APK reverse engineering.
- Redact public Markdown contact strings and add a deterministic CI anti-harvest gate for docs and Android source/resources.

## 0.3.1 — 2026-10-31

- Renamed Android app to **Remote for STR** in the launcher, native Devices toolbar, German/English UI, guided SoundTouch setup explanations and community email draft version field.
- Introduced signed release APK naming `Remote-for-STR-<version>.apk`. The update checker also recognizes historical `STR-Remote-<version>.apk` assets.
- Renamed development CI artifact to `remote-for-str-debug` and Gradle project display name to `RemoteForSTR`.
- Released Android `versionName=0.3.1` and `versionCode=12` after six on-device acceptance checks and an in-place signed upgrade from 0.3.0 preserving saved speakers/rooms.
- Left production Android application ID `app.strremote.android` and original signing certificate untouched, preserving update compatibility.
- Added documentation/version consistency verification to GitHub CI and sanitized the current files for two historical QA logs using reserved documentation IP addresses.
- GitHub repository was renamed to `K-Cosmo/remote-for-str-android` and direct API/release/source/support URLs were updated; added a regression assertion for the canonical Releases API URL. Published signed GitHub Release [`v0.3.1`](https://github.com/K-Cosmo/ragutis-remote-for-str/releases/tag/v0.3.1) without modifying the historic v0.3.0 release assets.


## 0.3.0 — 2026-10-30

New feature — guided SoundTouch Wi-Fi setup before installing STR:

- model-specific setup instructions and a four-step wizard (prepare, connect to Bose, choose WLAN, enter password);
- Android 10+ system-approved connection to the original Bose setup WLAN without requiring Internet;
- speaker-side site survey, accessible WLAN selection popup, manual SSID fallback, masked password with visibility toggle;
- one explicit user-triggered provisioning attempt; never automatically repeat WLAN credential transfer;
- animated transfer and bounded local-network verification; only identify success after the same Bose device responds on the phone's restored WLAN;
- a separate terminal result with STR installation guidance/link and no premature Finish button;
- grey Bose devices without STR shown separately in Devices, including persistent room assignment;
- finite STR discovery, deduplicated per-host probes and bounded endpoint-check concurrency to prevent an indefinite spinner;
- unchanged STR remote and Android 8/9 availability; Wi-Fi setup only on Android 10+;
- selected original-firmware hardware support: SoundTouch 20 III tested; SoundTouch 10 remains an experimental option;
- local-only speaker metadata; credentials never stored or logged. Bose's provisioning API uses cleartext HTTP on the temporary Bose network.
- application `versionName=0.3.0`, `versionCode=11`; Gradle/AGP/JDK build baseline unchanged.

## 0.2.1 — 2026-09-30

UX refinement:

- use a compact two-line title/device block while restoring the more comfortable Devices/Remote button size and slightly increasing vertical breathing room around the native header;
- keep a narrow native margin above and below the header so it does not visually collide with system icons or STR content;
- intercept Remote navigation when Wi-Fi is unavailable and show a native same-Wi-Fi guidance page instead of exposing Chromium's connection-error page;
- offer Retry plus a direct Android Wi-Fi settings action from that Remote guidance page;
- expose the same direct Android Wi-Fi settings action on the Devices page whenever Wi-Fi is unavailable;
- probe the selected STR endpoint before every recovery/device-selection WebView load so stale Chromium error content is never intentionally exposed;
- keep the WebView hidden behind a native connection-check state until the main STR page finishes successfully;
- persist the last known saved-speaker reachability and keep that visual state while background revalidation runs, changing green/red only after a new result;
- keep saved-speaker card geometry stable during background checks by using a short persisted Online/Offline/Unknown status instead of a long transient checking label;
- show saved-speaker reachability with explicit `Online` / `Offline` text;
- use a stronger green fill and 2 dp green border for saved/reachable devices;
- use a stronger red fill and 2 dp red border for saved devices that are currently unreachable from the app, including when the phone has no Wi-Fi path;
- keep the active probe/checking state neutral until reachability is known;
- present device metadata as `model · status` followed by `STR version · IP address`, with progressively smaller text;
- preserve current-speaker highlighting for unsaved reachable/current rows;
- bump application version to `0.2.1` / versionCode 10;
- keep Gradle 9.7.1 + AGP 9.4.1 unchanged.

## 0.2.0 — 2026-09-29

Speaker management:

- persist explicitly saved speakers independently of the current mDNS scan;
- merge saved and discovered representations using discovery identity with host fallback for unkeyed/manual endpoints;
- show the current speaker and allow quick switching through the existing endpoint path;
- keep unreachable saved speakers visible and actionable;
- make room assignment the obvious inline row action; assigning a room implicitly saves reachable speakers and successful manual endpoints;
- add optional room assignment with Wohnzimmer, Schlafzimmer, Küche, Bad, Kinderzimmer and Garten presets;
- persist built-in rooms with language-neutral IDs and localize only their display labels;
- allow arbitrary custom room labels;
- add an explicit delete icon for saved speakers with confirmation; removal hides the row immediately until the next fresh device search;
- move speaker guidance into highlighted hint/state panels instead of tiny footer-only text;
- keep the connected-speaker status on the remote screen compact instead of rendering it as a highlighted banner, but make the selected device/room label larger and bold enough to be noticed;
- make speaker rows directly tappable even with inline action controls, and provide an explicit Remote toolbar action to leave the device view;
- present device name and room together as the primary row title, with model/version and IP below in smaller text;
- remove the extra leading bullet before the selected device title in the device list; the active device stays indicated by card highlighting alone;
- make the highlighted device-management hint dismissible through an explicit text link and remember the dismissal locally;
- preserve comfortable spacing between `Gefundene Geräte` and the first speaker card when the hint is hidden;
- keep Gradle 9.7.1 + AGP 9.4.1 for the 0.2.0 feature line;
- bump application version to `0.2.0` / versionCode 9.

## 0.1.1 — 2026-09-27

Discovery and network resilience:

- require an available Wi-Fi transport before saved-endpoint probing, mDNS discovery or manual local probing;
- track matching Wi-Fi networks with `ConnectivityManager.NetworkCallback` instead of deprecated `allNetworks` enumeration;
- do not use Internet validation as an STR eligibility criterion;
- replace indefinite no-Wi-Fi discovery with a stable same-Wi-Fi guidance state and Retry action;
- stop mDNS discovery after a 10-second discovery window;
- show STR prerequisite guidance and an upstream `st-reborn.de` link when no STR device is found;
- distinguish no-device discovery from a discovered speaker whose STR web endpoint is unreachable;
- distinguish per-speaker endpoint checking from a completed unreachable probe;
- allow retry after Wi-Fi becomes available without requiring an app restart;
- keep WebView recovery on the same Wi-Fi-aware connection path;
- bump application version to `0.1.1` / versionCode 8;
- release tooling now derives signed artifact names from `versionName` and refuses dirty-tree release builds.

## 0.1.0 — 2026-09-26

Initial public release after MVP convergence and release hardening:

- STR discovery via `_streborn._tcp` with legacy `_soundtouchstick._tcp` support.
- Endpoint fallback across STR remote ports 8888 and 17008.
- Speaker picker, manual host entry and last-speaker persistence.
- Native Android wrapper around the existing STR phone remote with full-width WebView layout.
- Android 13+ back handling plus legacy fallback for older supported Android versions.
- Local-network permission handling/recovery and representative real-device STR control smoke tests.
- Hardened top-level WebView navigation restricted to the selected speaker host and STR ports.
- Required STR JavaScript/cleartext LAN access documented explicitly; no JavaScript bridge, tracking, cloud account or runtime AI integration.
- Independent adaptive/themed STR Remote launcher artwork.
- Gradle 9.7.1 frozen for the first release; daemon runtime pinned to Java 25 while application Java source/target remains 17.
- Local lint converged to 0 errors and one informational Gradle-version warning.
- GitHub Actions independently validates the Wrapper and builds debug/lint/release on Ubuntu/JDK 25.
- GitHub Actions helper runtimes updated to current Node-24-based action releases before the public release.
- Final application version promoted from `0.1.0-rc3` / versionCode 6 to `0.1.0` / versionCode 7.

## 0.1.0-rc3

Release-packaging convergence after the green rc2 lint/build pass:

- Recorded rc2 evidence: clean debug/lint build successful with 0 lint errors and 5 warnings; release assembly successful.
- Rebuilt launcher packaging as a true adaptive icon with a solid background and transparent foreground motif instead of using the complete square artwork as the background layer.
- Added the monochrome layer directly to the adaptive icon definition and removed duplicate v33 icon XML.
- Removed the app-packaged full-square source artwork; the original AI-generated source remains under `/artwork`.
- Pinned Gradle daemon JVM criteria to Java 25, matching the verified development JVM major version.
- Updated CI runtime from JDK 17 to JDK 25; application Java source/target remains 17.
- Kept Gradle 9.7.1 frozen for the first public release.

## 0.1.0-rc2

Release-hardening changes driven by the first full lint/toolchain evidence pass:

- Captured the verified local toolchain: Gradle 9.7.1 on JetBrains Runtime 25.0.3 using the Android Studio JBR.
- Recorded successful Gradle Wrapper generation and rc1 `assembleRelease` evidence.
- Added a narrowly scoped `GestureBackNavigation` lint suppression to the legacy Android 12L-and-earlier `onBackPressed()` fallback; modern devices continue to use `OnBackInvokedDispatcher`.
- Removed the obsolete `SDK_INT >= 26` Safe Browsing check because minSdk is already 26.
- Kept required STR JavaScript and cleartext LAN access with explicit local lint documentation instead of a global lint baseline.
- Hardened top-level WebView navigation so only the selected speaker host on ports 8888/17008 stays inside the app.
- Kept `neverForLocation` and documented its intentional API-level behavior.
- Integrated the approved independent STR Remote app icon, removed the obsolete `mipmap-anydpi-v26` qualifier, and added a themed monochrome icon for API 33+.
- Retained Gradle 9.7.1 for the 0.1.0 release despite the availability of 9.8.0; the upgrade is deferred to post-release maintenance.

## 0.1.0-rc1

Release-candidate consolidation of the verified MVP:

- Promoted the visually converged 0.1.2-dev implementation to the first public release-candidate version line (`0.1.0-rc1`).
- Confirmed real-device system-bar inset handling from the second screenshot/evidence pass.
- Confirmed the simplified discovery screen and readable discovered-speaker row on the real device.
- Confirmed the embedded STR WebView uses the full available native content width and reaches the content boundary above the navigation inset.
- Confirmed the 0.1.2 debug build completes without the deprecated back-navigation compiler warnings seen in 0.1.1-dev.
- Expanded the public GitHub README with STR prerequisite/setup, architecture, compatibility evidence, security/privacy, upstream relationship and AI-assisted-development transparency.
- Added BUILD-0002 real-device evidence and BUILD-0003 release-preparation/spec records.
- Kept WebView hidden-API/Bluetooth log messages and the PackageManager alignment message as documented non-blocking observations rather than adding speculative permissions/workarounds.

## 0.1.2-dev — layout convergence

- Applied system-bar insets so the native title/actions no longer intentionally render underneath status/navigation bars.
- Simplified the discovery screen to one state header and removed duplicate mDNS explanatory text.
- Replaced the large discovery spinner with a compact inline progress indicator.
- Simplified speaker-row details to reduce line wrapping and visual fragmentation.
- Removed global native horizontal padding from the content container so the embedded STR WebView can use the full available width and height.
- Moved connected-endpoint status visibility to the WebView state instead of showing it during discovery.
- Added Android 13+ `OnBackInvokedDispatcher` handling and retained a legacy fallback for older Android versions.
- Removed duplicated hard-coded app-version suffixes from HTTP/WebView user-agent strings.
- Removed four stale unused string resources discovered during static convergence.
- Added real-device BUILD-0001 evidence and BUILD-0002 layout-convergence documentation.

## 0.1.1-dev — baseline convergence

- Updated stable Android Gradle Plugin baseline from 9.4.0 to 9.4.1.
- Updated project/CI Gradle baseline from 9.6.0 to 9.7.1.
- Documented Daemon JVM criteria migration; pinning is deferred until the real Gradle JVM version is captured.
- Removed deprecated `android.useAndroidX=false` project option.
- Fixed Kotlin visibility leak in the discovery callback without making internal speaker models public.
- Established `/doc` as the normative source of truth and added Spec Kit-compatible development governance.
- Added Clean Code and AI coding guardrails.
- CI runs debug assembly plus Android lint.

## 0.1.0 — initial draft

Initial MVP source: discovery, endpoint fallback, speaker picker, persistence, manual host entry and WebView wrapper. The first supplied draft was not accepted because real build evidence exposed a Kotlin visibility compiler error.
