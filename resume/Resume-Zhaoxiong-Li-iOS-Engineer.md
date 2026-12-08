# Zhaoxiong Li

> 📌 **Internal only (excluded from the delivery HTML/PDF)**: When an interviewer asks about a resume line, use [简历条目-详细内容速查.md](简历条目-详细内容速查.md) to locate the doc/source/grep keyword in 30 seconds.

**iOS Engineer / Mobile Architect — Fintech Systems & AI Client Apps**

+86 150 1413 4223 ｜ 164508906@qq.com ｜ Shenzhen, China ｜ [GitHub](https://github.com/bearoops)

> iOS engineer and mobile architect with 12 years, the last three on financial-grade mobile architecture for Bank of China (Hong Kong). I own Hybrid front-end architecture across multiple banking apps and shipped eight reusable SDKs from scratch — crypto, anti-screenshot, QR scanning, agreement signing, PDF preview, handwriting signature, networking and certificate management. On the BOC Life SwiftUI app I delivered authentication, the design system and the networking layer, with compliance work covering anti-screenshot and end-to-end request encryption. I also built BearHttpServer, a zero-dependency HTTP/1.1 server on Network.framework, and a Flutter streaming AI client with SSE, retry continuation and offline snapshots. Spec-first with AI, tests as the quality gate. Open to iOS and mobile architect roles in fintech.

## Technical Skills

- **Architecture & iOS**: Swift (actors, async/await), Objective-C, JavaScript / TypeScript, Python (scripting); SwiftUI, UIKit, Core Animation, Auto Layout, custom controls and modifiers; MVVM, layered Repo / Request / Response design, Framework / XCFramework modularization, protocol-oriented TDD, performance tuning (preloading, prerendering, first-screen persistence).
- **Fintech security**: Anti-screenshot / anti-recording, AES/RSA, certificate validation and key exchange, end-to-end request encryption, biometrics, SSO.
- **Networking & data**: URLSession, socket subscriptions, Network.framework / NWListener, HTTP/1.1 implementation, SQLite / CoreData (threading and migration), encryption chains.
- **Hybrid & cross-platform**: Hybrid containers, JSBridge (25+ capabilities), multi-version offline packages, Cordova, WeChat Mini Programs, Flutter 3.50 / Dart 3.14.
- **AI client**: SSE (`dart:io HttpClient` / `package:http` conditional imports), `Stream` + `StringBuffer` rendering, `ListView.builder`, `flutter_markdown`, `sqflite`, token usage tracking.
- **Media & tooling**: PDFKit, AVFoundation, QR recognition (multi-code, GBK decoding), Git Hooks, SwiftPM, GitHub Actions CI, Swift Testing, SwiftLint, Appium.
- **Delivery workflow**: `spec → plan → code` AI-assisted workflow, release-readiness reviews, mutation testing, concurrency refactors; tests and code review as the quality gate.

## Professional Experience

### Bank of China (Hong Kong) — Hybrid Front-End Architecture / iOS Architect

**Sep 2023 – Present ｜ Shenzhen, on-site external consultant (three contract renewals via Yanke Digital → Digital China → iSoftStone)**

- Led Hybrid container architecture across multiple banking apps; shipped anti-screenshot / anti-recording protection for sensitive market data, account and agreement screens to meet bank compliance requirements, and unified back gestures, navigation and custom transitions across business lines.
- Built end-to-end request security — certificate handling → key exchange → request-body encryption/decryption → gzip / tar decoding — reaching **100% API encryption coverage** with no legacy endpoint left out.
- Designed multi-version offline packages with canary rollout and near-instant rollback, improving availability on weak or lost connections.
- Delivered password autofill in the advisory app by injecting a JS module into WebView using the `spec → plan → code` AI-assisted workflow, compressing repeated credential entry into one step.
- Added low-light detection, auto-zoom and QR position/size recognition to scanning, and replaced manual regression clicks with an Appium-based automated test framework.

### BOC Life — SwiftUI Core Developer

**Sep 2023 – Present ｜ Bank of China (Hong Kong) project**

- Delivered the full authentication flow: login, registration, password reset, **SSO**, Face ID / Touch ID, masked ID fields, image and SMS CAPTCHA with voice readout.
- Architected the network layer around a single `APIService` entry with BaseAPIRepo / Request / Response tiers and unified error-code mapping across **20+ business APIs**.
- Implemented **25+ JSBridge capabilities** (app info, logout, font scaling, localization, permissions, contacts, offline-package metadata, PDF opening, native navigation, sharing, dialogs, MFA, file upload, logging) and bridged AES crypto to JavaScript through `JavaScriptCrypto` to pass the security review.
- Established the SwiftUI design system and shared components — dynamic-height bottom sheet, unified dialogs and global loading — reused by subsequent business pages.

### Financial-Grade iOS SDK Library — Architecture Owner

**Sep 2023 – Present ｜ Bank of China (Hong Kong) project**

- Designed and shipped **8 independent Framework SDKs from scratch** — Crypto (AES-128, RSA-OAEP, PKCS1v15 sign/verify), AntiCapture, QRCode (QR recognition with multi-code and QR-object detection, plus GBK content decoding), Agreement (PDF preview, scroll-to-end confirmation and JS bridge), PDF Preview, Handwriting Signature (stroke capture and signature image export), Networking and Certificate — integrated on demand across the bank's app portfolio.
- Standardized SDK naming, semantic versioning and compatibility policy, and added Git Hooks (`pre-commit` / `commit-msg`) gates plus packaging / release scripts, turning manual SDK publishing into a single command without changing call sites.

## Earlier Experience

### Hainan Lajiaohong — iOS Engineer

**Sep 2021 – Sep 2023 ｜ Shenzhen**

- Delivered core modules of the "Tianxia Youyue" social app — recommendation feed, posts, IM conversations and task center — with heartbeat keep-alive, reconnection, message dedup, offline catch-up and draft retention for weak-network reliability.
- On "Zhuanyouyou", integrated real-name verification (ID-card OCR plus liveness detection) end to end, together with request encryption, location, IM and multi-level caching.

### Accenture — iOS Engineer

**Mar 2020 – Aug 2021 ｜ Shenzhen**

- Built Discover, fasting and profile modules for Huawei Health with chart drawing, animations, localization and Bluetooth connectivity.
- Revamped WeLink messaging (1:1 / group chats, forward, recall, quoted replies) with read receipts, unread badges and message statistics; handled reconnect, offline compensation and dedup, plus multi-threaded database access and schema migration.

### Rongyi Technology — iOS Engineer

**Sep 2017 – Mar 2020 ｜ Shenzhen**

- Built home, news, IPO subscription and profile modules for "Jieli Trading", a Hong Kong equities app; replaced polling with socket subscriptions (heartbeat, reconnect, incremental merge) and introduced a local first-screen snapshot to avoid empty cold starts.
- Designed a Cordova-based native–web bridge with a unified JS call and callback contract for Hybrid capabilities.

### Jinyuanzhi Technology — Front-End / Mini Program / iOS Engineer

**Sep 2014 – Aug 2017 ｜ Shenzhen**

- Designed iOS architecture and core features; defined a complete Bluetooth LE device communication protocol with the hardware team, solving scanning / filtering, characteristic-ID discovery and OTA firmware upgrades.
- Independently delivered the "Ami" merchant after-sales mini program and the "Shuoyan" utility with a custom BLE protocol.

## Open Source

### [BearHttpServer](https://github.com/bearoops/BearHttpServer) — Sole Author

**Nov 2026 – Present ｜ Swift 5.9 / Network.framework ｜ MIT ｜ v0.5.0**

- Zero-dependency HTTP/1.1 server for Apple platforms: `NWListener` / `NWConnection` connection management with limits on connections, idle timeouts and handler timeouts (504); HTTP/1.0 / 1.1, keep-alive, `Content-Length`, chunked encoding, `Expect: 100-continue` and bodyless `HEAD` responses.
- TLS/HTTPS via `SecIdentity` and PKCS#12, CR/LF sanitization against header injection, and graceful shutdown that drains in-flight requests.
- Streaming requests and responses with backpressure; `actor` + `async/await` concurrency; **92 Swift Testing cases**.
- Ships an optional `BearHttpServerRouting` module (`:name` / `*` routes, query / cookie parsing, 404 / 405 with `Allow`) with SwiftPM, GitHub Actions CI and SemVer; built `spec → plan → code` with AI-assisted release-readiness fixes, mutation testing and an NSLock → actor refactor.

### [Streaming AI Chat Demo](https://github.com/bearoops/demo-flutter) — Sole Author

**Dec 2026 – Present ｜ Flutter 3.50 / Dart 3.14 ｜ v1.0.0 ｜ [Live demo](https://bearoops.github.io/demo-flutter/)**

- Portfolio piece for AI client roles: one UI and parsing / retry stack across iOS, Android and Web; zero-config Mock mode by default, or any OpenAI-compatible streaming endpoint.
- Manual SSE framing (partial chunks, CRLF, heartbeats, multi-line data, `[DONE]`); `dart:io HttpClient` on IO and `package:http` on Web via conditional imports; token-by-token rendering with `Stream` and `StringBuffer`.
- Error-aware retry with exponential backoff: 401 / 400 / moderation fail fast, while network / 429 / 5xx / timeout errors retry with partial assistant content carried forward; background snapshots resume on foreground and prompt for recovery after process kill.
- `sqflite` persistence with schema migration and multi-session management, 6 error categories, context trimmed by character budget and token usage stored per message; `flutter analyze` clean, **159 tests passing**, Web build and GitHub Pages deployment.

## Education

**Hunan University of Science and Technology** — Bachelor's degree, 2010 cohort.
