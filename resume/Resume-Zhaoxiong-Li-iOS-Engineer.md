# Zhaoxiong Li

> 📌 **Internal only (excluded from the delivery HTML/PDF)**: When an interviewer asks about a resume line, use [简历条目-详细内容速查.md](简历条目-详细内容速查.md) to locate the doc/source/grep keyword in 30 seconds.

**iOS Engineer / Mobile Architect — Fintech Systems & AI Client Apps**

+86 150 1413 4223 ｜ 164508906@qq.com ｜ Shenzhen, China ｜ [GitHub](https://github.com/bearoops)

> 12 years in mobile development; over the last three, led the Hybrid front-end architecture and a financial-grade iOS SDK library at Bank of China (Hong Kong) — delivered eight SDKs from scratch (including a shared base SDK) covering the bank's app portfolio, and independently built the Bank of China Life SwiftUI app (authentication, design system, network layer). Well-versed in financial compliance (anti-screenshot / anti-recording, end-to-end API encryption and decryption, certificate validation and key exchange). Independently developed and open-sourced BearTools (foundation utility library), BearHttpServer, a streaming AI chat demo, FFmpegKit (audio/video bridge), and OpenGLKit (dual-backend rendering samples).

## Technical Skills

- **AI client & reliability**: SSE streaming with manual framing; **error-aware retry** (network/429/5xx retry, 401/400/moderation fail fast) with exponential backoff + jitter; **continuation** by replaying partial output as assistant history; background snapshots and cold-start recovery; 6 error categories, token usage, context trimming by budget.
- **Security decisions**: **100% API encryption coverage**, certificate validation and key exchange, anti-screenshot and anti-recording, biometrics and SSO.
- **Architecture & judgment**: 0→1 Hybrid containers and eight SDKs; MVVM / Repo-Request-Response layering, **protocol-oriented TDD** (protocols + injected test doubles), Swift Concurrency (actors / async-await) for state safety; **modularization and binary delivery** (Framework / XCFramework, static vs dynamic linkage, symbol stripping and code signing, SemVer compatibility); performance trade-offs (lazy load + preload; native first-screen snapshot in an early market-data project).
- **Stability & shared foundation**: built the shared base library under all eight SDKs — **crash-proof value access** (normalising nulls and mixed number/string/null server fields, falling back to defaults instead of crashing), a single permission entry point (prompts only when undetermined), two-step image compression (downsample with orientation fix, then step quality down to a target size), and unified `async throws` wrappers for album / camera / file-app picking.
- **AI collaboration quality gate**: `spec → plan → code` — every output is revised line by line until I can explain each trade-off out loud; **mutation testing verifies assertions actually catch regressions**, not assertion counts; P0/P1/P2 release-readiness reviews; Git Hooks + CI + an Appium E2E framework and test scripts built from scratch.
- **Cross-platform & foundations**: Flutter 3.50 / Dart 3.14, SwiftUI / UIKit, Hybrid containers and JSBridge (25+ capabilities), offline packages with canary rollout and instant rollback; Objective-C / JS / TS / Python collaboration; SQLite / CoreData, URLSession / Network.framework.
- **Web page open speed (offline packages + preloading)**: offline packages localize H5 assets and Native resolves them by domain + path without HTTP; preloading warms a WebView with `common.js` in the background, then swaps the hash so the Vue router loads only the target `business.js`. The win is on **subsequent page opens** only.
- **Media**: PDFKit, AVFoundation, QR recognition (multi-code, GBK decoding).
- **Audio/video & graphics**: Swift bridge over FFmpeg C API (probe; demux → decode → filter → encode → mux pipeline, IO-interrupt cancellation, HLS packaging); side-by-side AVFoundation comparison and VideoToolbox / AudioToolbox hardware encoding; OpenGL ES 3.0 and Metal dual-backend rendering (pipeline, lighting, blending, offscreen post-processing, instancing, particles) over shared `simd` math and geometry.

## Professional Experience

### Bank of China (Hong Kong) — Hybrid Front-End Architecture / iOS Architect

**Sep 2023 – Present ｜ Shenzhen · on-site at Bank of China (Hong Kong)**

- Led the 0→1 build of the Hybrid SDK and drove iterations with the three end teams to define a **shared JSAPI contract** — the key judgment was keeping the interface general, easy to use and extensible, so each platform wouldn't write its own and long-term maintenance cost wouldn't spiral out of control.
- Designed multi-version offline packages with module-version compatibility and fast **whole-set rollback** to a local old snapshot, no re-download.
- Built a custom scheme handler for streaming large files into WebView: URLSession forwards data while caching to disk on cache misses, then streams in 1MB chunks on hits; sidecar metadata restores response headers, a single writer avoids cache races, and an active-task set prevents callbacks after cancellation.
- Built configurable push/pop transitions (global toggle, per-page animation name, host-provided animators) and a progress-driven interactive back gesture; the edge gesture lets H5 go back first, then checks direction / edge / stack depth and stays mutually exclusive with the system pop gesture.
- **Appium E2E automation setup & test scripts**: built the end-to-end framework from scratch — TestNG + Maven for test organization, Appium Server (W3C WebDriver / XCUITest) driving WebDriverAgent to bridge Mac scripts to iPhone UI actions; wrote test scripts covering the core flows, using `accessibilityIdentifier` for Native and `data-testid` for stable WebView locating, with BaseTest / WebViewHelper encapsulating multi-WebView context switching and device udid / bundleId / WDA ports in CI env instead of hardcoding; failures preserve screenshots and page source for reproduction, paired with core API unit tests and **mutation testing to prove assertions actually catch regressions**.
- Used the in-house AI model to drive multi-platform logic alignment under SDD (`spec → plan → code`); revised every AI output line by line until I could explain each trade-off out loud, then ran code review and the quality gate uniformly before release; constrained AI output with domain models and conceptual integrity, and held periodic walkthroughs to confirm the team still owned the code.


### BOC Life — SwiftUI Core Developer

**Sep 2023 – Present ｜ Bank of China (Hong Kong) project**

- Delivered the full authentication flow: login, registration, password reset, **SSO**, Face ID / Touch ID, masked-format ID fields, image and SMS CAPTCHA with voice readout.
- Built login-form validation with a lightweight schema: required and email checks, all field-level errors resolved before submit and shown inline; invalid input blocks the request, and failures refresh CAPTCHA and clear the field.
- Architected the network layer around a single `APIService` entry with BaseAPIRepo / Request / Response tiers and unified error-code mapping across **20+ business APIs**.
- Implemented **25+ JSBridge capabilities** (app info, logout, font scaling, localization, permissions, contacts, offline-package metadata, PDF opening, native navigation, sharing, dialogs, MFA, file upload, logging) with whitelist-based authorization and parameter validation; passed the security review.
- Contributed to a financial-app security audit, breaking issues down by binary, resources, configuration, network and permissions; removed debug frameworks and test endpoints from Release, built a certificate-pinning inventory with expiry monitoring, tightened entitlements / Keychain groups to least privilege, evaluated anti-debugging / hardening options, and added pre-release residue scanning gates.
- Secured offline-bundle downloads in a native-only path: RSA-OAEP key exchange, double AES-CTR decryption and RSA signature verification before extraction. This path does not go through JSBridge.
- Established the SwiftUI design system and shared components — unified dialogs and global loading — reused by subsequent business pages.
- Integrated push registration and badge sync (`setBadgeCount` on iOS 17+, `applicationIconBadgeNumber` below); notification taps routed to the matching H5 notice-center page by payload, queued until login when needed, and forwarded to the page through the bridge.
- Added Universal Links with per-environment Associated Domains and AASA verification; SwiftUI `.onOpenURL` routes into a single handler that queues cold-start URLs until the main screen is ready, parses params from JSON or query, and dispatches to SSO, registration or home refresh.

### Financial-Grade iOS SDK Library — Architecture Owner

**Sep 2023 – Present ｜ Bank of China (Hong Kong) project**

- Designed and shipped **8 SDKs (including a shared base SDK) from scratch** — Logger (file logging, crash capture, upload policy), AntiCapture, QRCode (QR recognition with multi-code and QR-object detection, plus GBK content decoding), Agreement (PDF preview, scroll-to-end confirmation and JS bridge), Handwriting Signature (stroke capture and signature image export), Networking, Certificate, and a shared base SDK — integrated on demand across the bank's app portfolio.
- **Shared foundation & stability**: all eight SDKs sit on one base library that depends only on system frameworks and takes upper-layer capabilities via protocol injection, keeping dependencies one-way. Its core is **crash-proof value access** — server fields whose type is unstable (number / string / null) are normalised and fall back to defaults, turning a type-mismatch crash into a graceful degradation. Also covers a single permission entry point (prompts only when undetermined, with limited photo access handled separately), two-step image compression (downsample with orientation fix, then step quality down to a target size) and `async throws` wrappers for album / camera / file-app picking including security-scoped resource access.
- Standardized SDK naming, semantic versioning and compatibility policy — stable facades and protocols, additive options, deprecation windows — so call sites survive upgrades; added integration docs and samples, plus Git Hooks (`pre-commit` / `commit-msg`) gates plus packaging / release scripts, turning manual SDK publishing into a single command without changing call sites.

## Earlier Experience

### Hainan Lajiaohong — iOS Engineer

**Sep 2021 – Sep 2023 ｜ Shenzhen**

- Delivered core modules of the "Tianxia Youyue" social app — recommendation feed, posts, IM conversations and task center — with heartbeat keep-alive, reconnection, message dedup, offline catch-up and draft retention for weak-network reliability.
- On "Zhuanyouyou", integrated real-name verification (ID-card OCR plus liveness detection) end to end, together with request encryption, location, IM and multi-level caching.

### Accenture — iOS Engineer

**Mar 2020 – Aug 2021 ｜ Shenzhen**

- Built Discover, fasting and profile modules for Huawei Health; independently delivered multi-series charts (pixel-density thinning, reusable shape layers, incremental path updates), animations and localization; implemented BLE scan filtering, characteristic subscription, frame parsing and reconnect handling with CoreBluetooth.
- Revamped WeLink messaging (1:1 / group chats, forward, recall, quoted replies) with read receipts, unread badges and message statistics; handled reconnect, offline compensation and dedup, plus multi-threaded database access and schema migration.

### Rongyi Technology — iOS Engineer

**Sep 2017 – Mar 2020 ｜ Shenzhen**

- Built home, news, IPO subscription and profile modules for "Jieli Trading", a Hong Kong equities app; replaced polling with socket subscriptions (heartbeat, reconnect, incremental merge) and introduced a local first-screen snapshot to avoid empty cold starts.
- Designed a native–web bridge with a unified JS call and callback contract for Hybrid capabilities.

### Jinyuanzhi Technology — Front-End / Mini Program / iOS Engineer

**Sep 2014 – Aug 2017 ｜ Shenzhen**

- Designed iOS architecture and core features; defined a complete Bluetooth LE device communication protocol with the hardware team, solving scanning / filtering, characteristic-ID discovery and OTA firmware upgrades.
- Independently delivered a merchant after-sales mini program and a utility app with a custom BLE protocol.

## Open Source

### [BearTools](https://github.com/bearoops/bear-tools) — Sole Author

**Mar 2026 – Present ｜ Swift 5.9 / Objective-C / SwiftUI ｜ Apache 2.0 ｜ v0.1.0**

> Swift / Objective-C foundation utility library for Apple platforms, integrable via SwiftPM or Xcode, turning shared capabilities from production projects into a reusable base.

- **Namespacing & foundations**: Swift extensions live under the `.bear` namespace to avoid polluting system types; environment config and device mapping, a fixed-capacity `mmap` file logger (`MS_ASYNC` batched page writes, `MS_SYNC` flush before upload), MIME parsing / `UTType` conversion, and `async` pickers for album / camera / file-app picking.
- **Decoding & runtime**: reconstructs QR content from `CIQRCodeDescriptor.errorCorrectedPayload` per ISO/IEC 18004 bitstream, preserving raw bytes for GBK / GB18030 decoding; sensitive-view anti-capture, handwriting signature capture, memory and main-thread stall monitoring; **43 Swift Testing cases** (MIME / MmapFile / QRCodeParser).

### [BearHttpServer](https://github.com/bearoops/BearHttpServer) — Sole Author

**Nov 2026 – Present ｜ Swift 5.9 / Network.framework ｜ MIT ｜ v0.5.0**

> Zero-dependency HTTP/1.1 server for Apple platforms, embeddable in iOS/macOS apps for local or LAN services.

- **Protocol & concurrency**: `NWListener` / `NWConnection` with connection and timeout limits; HTTP/1.0/1.1, keep-alive, chunked, `Expect: 100-continue`, TLS/HTTPS; backpressured streaming and `actor` + `async/await` concurrency.
- **Reliability & engineering**: graceful shutdown draining in-flight requests, CR/LF header sanitization; SwiftPM + CI + SemVer, **92 Swift Testing cases with mutation testing**, `spec → plan → code`.

### [Streaming AI Chat Demo](https://github.com/bearoops/demo-flutter) — Sole Author

**Dec 2026 – Present ｜ Flutter 3.50 / Dart 3.14 ｜ v1.0.0 ｜ [Live demo](https://bearoops.github.io/demo-flutter/)**

> AI client portfolio piece: one UI and parsing / retry stack across iOS, Android and Web; zero-config Mock mode or any OpenAI-compatible streaming endpoint.

- **Streaming & reliability**: manual SSE framing with conditional imports; error-aware exponential backoff, partial-output continuation, background snapshots and cold-start recovery.
- **Data & quality**: `sqflite` sessions and drafts, 6 error categories, context budget trimming; `flutter analyze` clean, **160+ tests passing**, GitHub Pages deployment.

### [FFmpegKit / BearDemo](https://github.com/bearoops/FFmpegKit) — Sole Author

**Dec 2026 – Present ｜ Swift 5.9 / FFmpeg 9.0.3 / AVFoundation / VideoToolbox ｜ MIT**

> iOS / macOS audio-video demo app plus a pure Swift bridge, comparing FFmpeg, AVFoundation and low-level hardware frameworks on the same tasks with measurable time and output size.

- **Bridge & samples**: `FFmpegProbe` / `FFmpegTranscoder` facades over a single demux → decode → filter → encode → mux pipeline with `AVIOInterruptCB` cancellation; 16 FFmpeg + 6 paired AVFoundation + 4 VideoToolbox / AudioToolbox samples.
- **Engineering & licensing**: custom slim arm64 `FFmpeg.xcframework` (LGPL 2.1+, no GPL components), SwiftPM / Xcode dual integration, automatic `mpeg4` fallback on simulator.

### [OpenGLKit](https://github.com/bearoops/OpenGLKit) — Sole Author

**Dec 2026 – Present ｜ SwiftUI / OpenGL ES 3.0 / Metal ｜ MIT**

> Dual-backend graphics sample app: 9 classic examples each implemented in full for both OpenGL ES 3.0 and Metal over shared geometry and matrix math, with live backend switching.

- **Architecture & coverage**: `GLExampleRenderer` / `MetalExampleRenderer` unify lifecycle, `CAEAGLLayer` and `MTKView` canvases, shared `simd` math and geometry; covers pipeline, lighting, blending, FBO post-processing, instancing and particles.
- **Engineering depth**: handles NDC depth-range differences, Metal 256-byte uniform alignment, depth-attachment matching and GL teardown timing; validated with Metal API Validation enabled.

## Education

**Hunan University of Science and Technology** — Bachelor's degree, 2010 cohort.
