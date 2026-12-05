# Zhaoxiong Li

**iOS Engineer / Mobile Architect — Fintech Systems & AI Client Apps**

+86 150 1413 4223 ｜ 164508906@qq.com ｜ Shenzhen, China ｜ [GitHub](https://github.com/bearoops)

> iOS engineer and mobile architect with 12 years building consumer and enterprise apps, the last three focused on financial-grade mobile architecture for Bank of China (Hong Kong). I own the Hybrid front-end architecture across multiple banking apps and designed seven reusable SDKs from scratch — crypto, anti-screenshot, card OCR, agreement signing, PDF, networking and certificate management — now shared across the bank's entire app portfolio. On the BOC Life SwiftUI app I delivered the full authentication stack (login, SSO, biometrics), the design system and the networking layer, with compliance work covering anti-screenshot, end-to-end request encryption and certificate/key exchange. I also build in the open: BearHttpServer, a zero-dependency HTTP/1.1 server on Network.framework, and a Flutter streaming AI client with SSE parsing, retry continuation and offline snapshots. I work spec-first with AI-assisted workflows, keeping tests and code review as the quality gate.

## Target Roles

iOS Engineer · Mobile Architect · AI Client Engineer (fintech, internet, remote)

## Core Competencies

- **Architecture**: Native + Hybrid container architecture, SDK modularization (Framework / XCFramework), MVVM layering, network-layer abstraction.
- **Financial security**: Anti-screenshot / anti-recording, AES/RSA encryption, certificate validation and key exchange, end-to-end request encryption, biometrics and SSO.
- **AI client engineering**: SSE framing, token-by-token rendering, error-aware retry and continuation, SQLite persistence, token usage tracking; 159 tests and a live Web demo.
- **Low-level networking**: Hand-written HTTP/1.1 server on Network.framework (`NWListener` / `NWConnection`) with TLS, chunked encoding, keep-alive, conditional requests and streaming backpressure; Swift Concurrency (actors, async/await).
- **Engineering discipline**: Git Hooks quality gates, SDK packaging and release pipelines, SwiftPM, GitHub Actions CI, SwiftLint, Appium, Swift Testing.
- **AI-assisted delivery**: `spec → plan → code` workflow; release-readiness reviews, mutation testing and concurrency refactors, with tests and standards as the gate on AI output.

## Technical Skills

| Area | Technologies |
| --- | --- |
| Languages | **Swift** (actors, async/await), **Objective-C**, JavaScript / TypeScript, Python (scripting) |
| UI | **SwiftUI**, UIKit, Core Animation, Auto Layout, custom controls and modifiers |
| Architecture | MVVM, layered Repo / Request / Response design, protocol-oriented TDD, modular SDKs |
| Networking & data | URLSession, socket subscriptions, **Network.framework / NWListener**, HTTP/1.1 implementation, SQLite / CoreData (threading and migration), encryption chains |
| Hybrid / cross-platform | Hybrid containers, JSBridge (25+ capabilities), multi-version offline packages, Cordova, WeChat Mini Programs; Flutter 3.50 / Dart 3.14 |
| AI client | SSE (`dart:io HttpClient` / `package:http` conditional imports), `Stream` + `StringBuffer` rendering, `ListView.builder` lazy loading, `flutter_markdown`, `sqflite`, `stream_options.usage` |
| Media & ML | PDFKit, AVFoundation, OpenCV, PaddleLite offline OCR, 3D Touch |
| Quality & tooling | Git Hooks, CocoaPods / private pods, XCFramework packaging, SwiftPM, GitHub Actions, Swift Testing, SwiftLint, Appium, GrowingIO |

## Professional Experience

### Bank of China (Hong Kong) — Hybrid Front-End Architecture / iOS Architect

**Sep 2023 – Present ｜ Shenzhen, on-site external consultant (three contract renewals via Yanke Digital → Digital China → iSoftStone)**

- Led Hybrid container architecture iterations across multiple business-line apps; shipped anti-screenshot and anti-recording protection for sensitive market data, account and agreement screens to meet bank compliance requirements.
- Built end-to-end request security — certificate handling → key exchange → request-body encryption/decryption → gzip / tar decoding — reaching **100% API encryption coverage** with no legacy endpoint left out.
- Designed multi-version offline packages with canary rollout and near-instant rollback, improving availability on weak or lost connections.
- Unified back gestures, navigation and custom transitions across business lines, fixing cross-app consistency defects.
- Delivered password autofill in the advisory app by injecting a JS module into WebView using the `spec → plan → code` AI-assisted workflow, compressing repeated credential entry into one step.
- Added low-light detection, auto-zoom and QR position/size recognition to scanning; replaced manual regression clicks with an Appium-based automated test framework.
- Served as the front-end technical point of contact with bank technology, product, QA and multiple vendors; maintained iOS coding standards and a code-review checklist.

### BOC Life — SwiftUI Core Developer

**Sep 2023 – Present ｜ Bank of China (Hong Kong) project**

- Delivered the full authentication flow: login, registration, password reset, **SSO**, Face ID / Touch ID, masked ID fields, image and SMS CAPTCHA with voice readout.
- Architected the network layer around a single `APIService` entry with BaseAPIRepo / Request / Response tiers and unified error-code mapping across **20+ business APIs**.
- Implemented **25+ JSBridge capabilities**, covering app info, logout, font scaling, localization, permission checks, contacts, offline-package metadata, PDF opening, native navigation, sharing, dialogs, MFA, file upload and logging.
- Wrapped AES encryption and bridged crypto algorithms to JavaScript through `JavaScriptCrypto`; passed the security review.
- Built shared components — dynamic-height bottom sheet, unified dialogs and global loading — reused by subsequent business pages.

### Financial-Grade iOS SDK Library — Architecture Owner

**Sep 2023 – Present ｜ Bank of China (Hong Kong) project**

- Designed and shipped **7 independent Framework SDKs from scratch** — Crypto (AES-128, RSA-OAEP, PKCS1v15 sign/verify), AntiCapture, Card (PaddleLite offline bank-card OCR), Agreement (PDF preview, scroll-to-end confirmation and JS bridge), PDF, Networking and Certificate — integrated on demand across the bank's app portfolio.
- Standardized SDK naming, semantic versioning and compatibility policy so consuming teams could upgrade without changing call sites.
- Added Git Hooks (`pre-commit` / `commit-msg`) gates and packaging / release scripts, turning manual SDK publishing into a single command.

### Hainan Lajiaohong — iOS Engineer

**Sep 2021 – Sep 2023 ｜ Shenzhen**

- Delivered core modules of the "Tianxia Youyue" social app: recommendation feed, nearby people and filters, photo/text posts, likes and comments, image preview, IM conversations, unread counts and delivery receipts.
- Handled heartbeat keep-alive, reconnection, duplicate / out-of-order messages and offline catch-up; added draft retention and upload retry to reduce drop-off in the publishing flow.
- On "Zhuanyouyou", integrated real-name verification end to end (ID-card OCR plus liveness detection), together with request encryption, location, IM, image loading and multi-level caching.
- Introduced SwiftLint to unify code style and systematically fixed retain cycles around timers and observers.

### Accenture — iOS Engineer

**Mar 2020 – Aug 2021 ｜ Shenzhen**

- **Huawei Health**: built Discover, fasting and profile modules with native/web interaction; implemented chart drawing, animations, localization and Bluetooth hardware connectivity.
- **WeLink (Huawei enterprise collaboration)**: revamped messaging views — 1:1 / group chats, forward, favorite, recall, delete, quoted replies and location messages — and unified message actions.
- Delivered read receipts, unread badges and message statistics for notification reachability; handled long-connection reconnect, offline compensation and message deduplication / sorting.
- Managed multi-threaded database access and schema migration; unified workbench, approval and announcement cards into the message stream.

### Rongyi Technology — iOS Engineer

**Sep 2017 – Mar 2020 ｜ Shenzhen**

- Built home, news, IPO subscription and profile modules for "Jieli Trading", a Hong Kong stock trading and market-data app.
- Replaced polling with socket subscriptions for real-time quotes (heartbeat, reconnect, incremental merge); introduced a local first-screen snapshot to avoid empty cold starts and repeated full requests.
- Designed a Cordova-based native–web bridge with a unified JS call and callback contract; added 3D Touch shortcuts and GrowingIO event tracking across browse → detail → subscription.
- Integrated push, sharing and login as shared infrastructure reused by multiple business pages.

### Jinyuanzhi Technology — Front-End / Mini Program / iOS Engineer

**Sep 2014 – Aug 2017 ｜ Shenzhen**

- Designed iOS architecture and core features; defined a complete Bluetooth LE device communication protocol with the hardware team, solving scanning / filtering, characteristic-ID discovery and OTA firmware upgrades.
- Independently delivered the "Ami" merchant after-sales mini program (smart customer service, QR recognition) and the "Shuoyan" utility (custom BLE protocol, community and profile).

## Open Source

### [BearHttpServer](https://github.com/bearoops/BearHttpServer) — Sole Author

**Nov 2026 – Present ｜ Swift 5.9 / Network.framework ｜ MIT ｜ v0.5.0**

- Zero-dependency HTTP/1.1 server for Apple platforms: `NWListener` / `NWConnection` connection management with limits on connections, idle timeouts and handler timeouts (504); HTTP/1.0 / 1.1, keep-alive, `Content-Length`, chunked encoding, `Expect: 100-continue` and bodyless `HEAD` responses.
- TLS/HTTPS via `SecIdentity` and PKCS#12 loading, CR/LF sanitization against header injection, and graceful shutdown that drains in-flight requests.
- ETag generation (FNV-1a) with `If-None-Match` (weak tags and lists) and `If-Modified-Since`, returning 304 on a cache hit.
- Streaming requests and responses with backpressure; `actor` + `async/await` concurrency; **92 Swift Testing cases**.
- Optional `BearHttpServerRouting` module for `:name` / `*` routes, query and cookie parsing, 404 / 405 with `Allow`; `BR`-prefixed Objective-C interface for legacy projects; SwiftPM, GitHub Actions CI, SemVer and CHANGELOG.
- AI-assisted practice: `spec → plan → code`, P0 / P1 / P2 release-readiness fixes (CRLF injection, request smuggling, concurrency safety), mutation testing to validate assertions, and an NSLock → actor refactor.

### [Streaming AI Chat Demo](https://github.com/bearoops/demo-flutter) — Sole Author

**Dec 2026 – Present ｜ Flutter 3.50 / Dart 3.14 ｜ v1.0.0 ｜ [Live demo](https://bearoops.github.io/demo-flutter/)**

- Portfolio piece for AI client roles: one UI and parsing / retry stack across iOS, Android and Web; zero-config Mock mode by default, or any OpenAI-compatible streaming endpoint.
- Manual SSE framing (partial chunks, CRLF, heartbeats, multi-line data, `[DONE]`); `dart:io HttpClient` on IO and `package:http` on Web via conditional imports; token-by-token rendering with `Stream` subscription and `StringBuffer`.
- Error-aware retry with exponential backoff: 401 / 400 / moderation fail fast, while network / 429 / 5xx / timeout errors retry with partial assistant content carried forward; background snapshots resume on foreground and prompt for recovery after process kill.
- `sqflite` persistence with schema migration and multi-session management; 6 error categories; multi-turn context trimmed by character budget; token usage stored per message (Mock values marked `≈`).
- Markdown rendering, copy / delete, bilingual UI and lazy loading of 500 messages (fewer than 60 widgets in viewport); `flutter analyze` clean, **159 tests passing**, Web build and GitHub Pages deployment.

## Education

**Hunan University of Science and Technology** — Bachelor's degree (full-time, national enrollment), 2010 cohort.

## Working Style

- **Architecture and details**: define SDK interfaces and layering, but also chase a single gesture conflict until it is consistent.
- **Compliance first**: years in banking and insurance; think about security boundaries before writing implementation.
- **Reusable standards**: turn experience into conventions, checklists and documentation to prevent repeat issues.
- **AI-augmented, test-gated delivery**: use `spec → plan → code` to move faster without lowering the quality bar.
