# Zhaoxiong Li

> 📌 **Internal only (excluded from the delivery HTML/PDF)**: When an interviewer asks about a resume line, use [简历条目-详细内容速查.md](简历条目-详细内容速查.md) to locate the doc/source/grep keyword in 30 seconds.

**iOS Engineer / Mobile Architect — Fintech Systems & AI Client Apps**

+86 150 1413 4223 ｜ 164508906@qq.com ｜ Shenzhen, China ｜ [GitHub](https://github.com/bearoops)

> iOS engineer and mobile architect with 12 years, the last three on financial-grade mobile architecture for Bank of China (Hong Kong). My focus is the part AI gets wrong: **streaming reliability** (SSE framing, error-aware retry, continuation after broken streams, foreground snapshots) and **security decisions** (100% API encryption coverage, certificate pinning, anti-screenshot). I own Hybrid architecture and eight SDKs shipped from scratch, and built two open-source projects — BearHttpServer (HTTP/1.1 on Network.framework) and a Flutter streaming AI client — as demoable proof. I work spec-first with AI, but treat it as an editor, not an author: I rewrite each output and verify tests with mutation testing rather than counting assertions. Open to AI client / mobile architect roles.

## Technical Skills

- **AI client & reliability (primary)**: SSE streaming with manual framing; **error-aware retry** (network/429/5xx retry, 401/400/moderation fail fast) with exponential backoff + jitter; **continuation** by replaying partial output as assistant history; foreground snapshots and cold-start recovery; 6 error categories, token usage, context trimming by budget.
- **Security decisions**: **100% API encryption coverage**, certificate validation and key exchange, anti-screenshot, biometrics and SSO; algorithm choices (AES-128, RSA-OAEP for encryption, PKCS1v15 for signing) made for concrete threat models.
- **Architecture & judgment**: 0→1 Hybrid containers and eight SDKs; MVVM / Repo-Request-Response layering, **protocol-oriented TDD** (protocols + injected test doubles), Swift Concurrency (actors / async-await) for state safety; **modularization and binary delivery** (Framework / XCFramework, static vs dynamic linkage, symbol stripping and code signing, SemVer compatibility); performance trade-offs (first-screen snapshots, lazy load + preload).
- **Stability & shared foundation**: built the shared base library under all eight SDKs — **crash-proof value access** (normalising nulls and mixed number/string/null server fields, falling back to defaults instead of crashing), a single permission entry point (prompts only when undetermined), two-step image compression (downsample with orientation fix, then step quality down to a target size), and unified `async throws` wrappers for album / camera / file-app picking.
- **AI collaboration quality gate**: `spec → plan → code` — every output is revised line by line until I can explain each trade-off out loud; **mutation testing verifies assertions actually catch regressions**, not assertion counts; P0/P1/P2 release-readiness reviews; Git Hooks + CI + Appium E2E (60% coverage).
- **Cross-platform & foundations**: Flutter 3.50 / Dart 3.14, SwiftUI / UIKit, Hybrid containers and JSBridge (25+ capabilities), offline packages with canary rollout and instant rollback; Objective-C / JS / TS / Python collaboration; SQLite / CoreData, URLSession / Network.framework.
- **Media**: PDFKit, AVFoundation, QR recognition (multi-code, GBK decoding).

## Professional Experience

### Bank of China (Hong Kong) — Hybrid Front-End Architecture / iOS Architect

**Sep 2023 – Present ｜ Shenzhen, on-site external consultant (three contract renewals via Yanke Digital → Digital China → iSoftStone)**

- Led Hybrid container architecture across multiple banking apps; shipped anti-screenshot / anti-recording protection for sensitive market data, account and agreement screens to meet bank compliance requirements. On the life-insurance app, unified back gestures, navigation and custom transitions across business lines.
- Built end-to-end request security — certificate handling → key exchange → request-body encryption/decryption — reaching **100% API encryption coverage** with no legacy endpoint left out; gzip/tar decoding belonged to the Certificate SDK for batch certificate bundles, not to the request path.
- Contributed to a financial-app security audit across binary, resources, configuration, network and permissions; removed debug frameworks and test endpoints from Release, built a certificate-pinning inventory with expiry monitoring, tightened entitlements / Keychain groups to least privilege, evaluated anti-debugging / hardening options, and added pre-release residue scanning gates.
- Designed multi-version offline packages with canary rollout and near-instant rollback, improving availability on weak or lost connections.
- Built a custom scheme handler for streaming large files into WebView: URLSession forwards data while caching to disk, cache hits stream in 1MB chunks; sidecar metadata restores response headers, a single writer avoids cache races, and an active-task set prevents callbacks after cancellation.
- Built configurable push/pop transitions (global toggle, per-page animation name, host-provided animators) and a progress-driven interactive edge-back gesture; H5 back history takes priority, with direction/edge/stack checks and mutual exclusion with the system pop gesture.
- Delivered password autofill by injecting a JS module into WebView — sensitive entry captured and encrypted at rest, repeated input reduced to one step. Built with `spec → plan → code`; **AI generated the draft, I owned the security review and every rewrite**.
- Replaced manual regression with an Appium-based E2E framework (60% coverage), using mutation testing to prove the assertions catch regressions rather than inflating a number.

### BOC Life — SwiftUI Core Developer

**Sep 2023 – Present ｜ Bank of China (Hong Kong) project**

- Delivered the full authentication flow: login, registration, password reset, **SSO**, Face ID / Touch ID, masked-format ID fields, image and SMS CAPTCHA with voice readout.
- Built login-form validation with a lightweight schema: required and email checks, all field-level errors resolved before submit and shown inline; invalid input blocks the request, and failures refresh CAPTCHA and clear the field.
- Architected the network layer around a single `APIService` entry with BaseAPIRepo / Request / Response tiers and unified error-code mapping across **20+ business APIs**.
- Implemented **25+ JSBridge capabilities** (app info, logout, font scaling, localization, permissions, contacts, offline-package metadata, PDF opening, native navigation, sharing, dialogs, MFA, file upload, logging) with whitelist-based authorization and parameter validation; passed the security review.
- Secured offline-bundle downloads in a native-only path: RSA-OAEP key exchange, double AES-CTR decryption and RSA signature verification before extraction. This path does not go through JSBridge.
- Established the SwiftUI design system and shared components — unified dialogs and global loading — reused by subsequent business pages.
- Integrated push registration and badge sync (`setBadgeCount` on iOS 17+, `applicationIconBadgeNumber` below); notification taps routed to the matching H5 notice-center page by payload, queued until login when needed, and forwarded to the page through the bridge.
- Added Universal Links with per-environment Associated Domains and AASA verification; SwiftUI `.onOpenURL` routes into a single handler that queues cold-start URLs until the main screen is ready, parses params from JSON or query, and dispatches to SSO, registration or home refresh.

### Financial-Grade iOS SDK Library — Architecture Owner

**Sep 2023 – Present ｜ Bank of China (Hong Kong) project**

- Designed and shipped **8 independent Framework SDKs from scratch** — Logger (file logging, crash capture, upload policy), AntiCapture, QRCode (QR recognition with multi-code and QR-object detection, plus GBK content decoding), Agreement (PDF preview, scroll-to-end confirmation and JS bridge), PDF Preview, Handwriting Signature (stroke capture and signature image export), Networking and Certificate — integrated on demand across the bank's app portfolio.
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
- Independently delivered the "Ami" merchant after-sales mini program and the "Shuoyan" utility with a custom BLE protocol.

## Open Source

### [BearHttpServer](https://github.com/bearoops/BearHttpServer) — Sole Author

**Nov 2026 – Present ｜ Swift 5.9 / Network.framework ｜ MIT ｜ v0.5.0**

- Zero-dependency HTTP/1.1 server for Apple platforms: `NWListener` / `NWConnection` connection management with limits on connections, idle timeouts and handler timeouts (504); HTTP/1.0 / 1.1, keep-alive, `Content-Length`, chunked encoding, `Expect: 100-continue` and bodyless `HEAD` responses.
- TLS/HTTPS via `SecIdentity` and PKCS#12, CR/LF sanitization against header injection, and graceful shutdown that drains in-flight requests.
- Streaming requests and responses with backpressure; `actor` + `async/await` concurrency; **92 Swift Testing cases, with mutation testing to confirm assertions catch real regressions**.
- Ships an optional `BearHttpServerRouting` module with SwiftPM, GitHub Actions CI and SemVer; built `spec → plan → code` — AI-assisted but human-reviewed — with P0/P1/P2 release-readiness gates; completed an NSLock → actor refactor, moving from manual locking to language-level guarantees.

### [Streaming AI Chat Demo](https://github.com/bearoops/demo-flutter) — Sole Author

**Dec 2026 – Present ｜ Flutter 3.50 / Dart 3.14 ｜ v1.0.0 ｜ [Live demo](https://bearoops.github.io/demo-flutter/)**

- Portfolio piece for AI client roles: one UI and parsing / retry stack across iOS, Android and Web; zero-config Mock mode by default, or any OpenAI-compatible streaming endpoint.
- Manual SSE framing (partial chunks, CRLF, heartbeats, multi-line data, `[DONE]`); `dart:io HttpClient` on IO and `package:http` on Web via conditional imports; token-by-token rendering with `Stream` and `StringBuffer`.
- Error-aware retry with exponential backoff: 401 / 400 / moderation fail fast, while network / 429 / 5xx / timeout errors retry with partial assistant content carried forward; background snapshots resume on foreground and prompt for recovery after process kill.
- `sqflite` persistence with schema migration and multi-session management, 6 error categories, context trimmed by character budget and token usage stored per message; `flutter analyze` clean, **159 tests passing**, Web build and GitHub Pages deployment.

## Education

**Hunan University of Science and Technology** — Bachelor's degree, 2010 cohort.
