<div align="center">

<!-- Replace with your hero banner (recommended: 1280×400 px PNG/WebP, dark background matching your primary theme) or app logo (256×256 px) -->
<!-- ![AniLeaf Banner](assets/banner.png) -->

# AniLeaf

**A native Android client for AniList built with Jetpack Compose, custom AGSL fluid-glass surfaces, and offline-first library tracking.**

[![Download Latest APK](https://img.shields.io/badge/Download-Latest%20APK%20(GitHub%20Releases)-3DB4F2?style=for-the-badge&logo=android&logoColor=white)](https://github.com/imijacika/AniLeaf/releases/latest)
[![Get it on Obtainium](https://img.shields.io/badge/Track%20with-Obtainium-8E44AD?style=for-the-badge&logo=android&logoColor=white)](https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/imijacika/AniLeaf)

**Requires Android 9.0 (API 28) or higher** · **AniList account required for library sync, social features, and notifications**

</div>

---

## Screenshots

<p align="center">
  <img src="assets/screenshots/home.jpg" width="30%" alt="Home" />
  &nbsp;
  <img src="assets/screenshots/library.jpg" width="30%" alt="Library" />
  &nbsp;
  <img src="assets/screenshots/explore.jpg" width="30%" alt="Explore" />
</p>

<p align="center">
  <img src="assets/screenshots/profile.jpg" width="30%" alt="Profile" />
  &nbsp;
  <img src="assets/screenshots/notifications.jpg" width="30%" alt="Notifications" />
</p>

### Motion and Interaction Demos

<p align="center">
  <img src="assets/demos/navigation_and_completion.webp" width="30%" alt="Navigation and Series Completion Animation" />
  &nbsp;&nbsp;
  <img src="assets/demos/library_grouping.webp" width="30%" alt="Library Grouping Expansion Animation" />
  &nbsp;&nbsp;
  <img src="assets/demos/activity_reply.webp" width="30%" alt="Activity Reply" />
</p>

---

## Key Features

### Library and Tracking
- **Anime and Manga Management:** Dedicated tabs for Watching/Reading, Planning, Completed, Ranked, Paused, and Dropped, with per-category sorting (Last Updated, Title, Score, Progress) and instant in-library search.
- **Series Grouping:** Optional franchise grouping that collapses sequels, seasons, and extras under a single root entry with aggregated progress, scores, and expansion into individual titles.
- **Fast Progress Updates:** One-tap `+1` episode/chapter increments with debounced syncing, AniList `activityMergeTime` range-anchor support (preserving clean episode ranges in your feed), and an animated completion celebration prompt.
- **Full Entry Editor:** Edit status, episode/chapter/volume progress, score, start/finish dates, repeat count, private/hidden-from-status flags, and notes.
- **Offline-First Resilience:** Progress and list edits apply optimistically to local storage immediately and queue for background sync when offline.

### Discovery and Airing Schedule
- **Home Dashboard:** Combines Continue Watching/Reading, Friend Activity Stories, and a personal upcoming airing schedule in one view.
- **Explore and Multi-Scope Search:** Browse curated seasonal/trending sections or search across Anime, Manga, Characters, Staff, Studios, and Users.
- **Advanced Filtering:** Full-screen filter builder supporting genres, tags, release year, format, airing status, score range, and 3-tier adult content filtering.
- **Rich Detail Pages:** Dedicated views for Media, Characters, Staff/Voice Actors, and Studios with paginated cast/staff lists, relations, recommendations, score distributions, reviews, and related forum threads.
- **Weekly Airing Schedule:** Day-grouped airing calendar with My List filtering and local timezone conversion.

### Social, Community, and Stories
- **Friend Activity Stories:** Story-style viewer on Home for recent updates from followed users, with viewed state persistence and per-user hide/mute controls.
- **Activity Feed and Forums:** Browse global or following activity feeds (status updates and list entries) and forum threads with nested comment trees and thread subscription toggles.
- **Reviews and Rich Markup:** Read, vote on, and write media reviews; native rendering of AniList Markdown/HTML including collapsible spoilers, aligned blocks, `@mentions`, YouTube/WebM embeds, and inline AniList media links.
- **Composers, Drafts and Attachments:** Full-screen composers for activities, threads, and reviews with automatic local draft persistence, GIF search picker (powered by KLIPY), and configurable image upload providers (Catbox, Litterbox, or custom endpoint).
- **Local Bookmarks:** Save activities, replies, forum threads, and reviews locally for quick reference.

### Notifications
- **Smart 24-Hour Grouping:** Automatically merges duplicate mention + reply notifications from the same event, groups likes on the same post across multiple users, and groups multiple likes from the same user within a 24-hour window.
- **Efficient Category Filtering:** Derives category sub-tabs locally from the latest feed with timestamp overlap gap detection and on-demand history loading.
- **Background Alerts:** Optional WorkManager background polling with separate Android notification channels for Social and Replies and Airing Episodes, deep-linking directly to the target activity, reply, thread comment, or media.

### UI, Navigation, and Personalization
- **Fluid-Glass Surfaces:** Translucent floating navigation bar, top bars, action buttons, and bottom sheets with live backdrop refraction and blur (can be toggled off in Settings).
- **7 Dark Themes:** AniList Navy, Monochrome, Obsidian and Emerald, Midnight Amethyst, Cyber Amber, Crimson Eclipse, and Marlene. Expanded custom color theming coming soon.
- **Deep Linking:** Handles `anilist.co` URLs directly for anime, manga, characters, staff, studios, users, activities, reviews, and forum threads.
- **Configurable UX:** Toggle haptics, completion prompt behavior, glass effects, and navigation transitions (shared-element morph vs. native activity transitions).

---

## Architecture and Engineering Highlights

### Core Tech Stack
- **Language and UI:** Kotlin 2.2, Jetpack Compose (Material 3, `SharedTransitionLayout` / `sharedBounds`, `HorizontalPager`), Type-Safe Navigation Compose (`kotlinx.serialization`).
- **Networking and GraphQL:** Apollo Kotlin 4 (runtime + 10 MB normalized memory cache) backed by OkHttp and AniList's GraphQL API.
- **Local Persistence and Sync:** Room 2.7 (KSP, 9 entities covering library entries, media cache, explore sections, pending mutations, bookmarks, and composer drafts with explicit schema migrations) and WorkManager 2.10.
- **Media and Parsing:** Coil 3 (OkHttp network fetcher, 250 MB disk cache, `AnimatedImageDecoder` for GIF/WebP playback), Jsoup (DOM-based AniList HTML/Markdown parser), AndroidX Browser (Custom Tabs for OAuth), and ProfileInstaller.

### Custom Fluid-Glass and Motion Pipeline
- **In-House Backdrop Capture:** Rather than relying on third-party blur wrappers, AniLeaf records live screen content into a Compose `GraphicsLayer` (`rememberGraphicsLayer` / `drawLayer`) and projects it into floating chrome with scroll-synchronized invalidation.
- **Tiered GPU Shader Rendering:**
  - **Android 13+ (API 33+):** Custom **AGSL `RuntimeShader`** implementing capsule-edge meniscus refraction and a moving convex lens with dynamic chromatic dispersion, chained with `RenderEffect.createBlurEffect` via `RenderEffect.createChainEffect`.
  - **Android 12 (API 31–32):** Hardware-accelerated `RenderEffect.createBlurEffect` backdrop blur.
  - **Android 9–11 (API 28–30) and Low-Effects Mode:** Zero-blur matte acrylic fallback using a pre-allocated 96×96 deterministic `BitmapShader` micro-grain tile.
- **Edge-to-Edge and Predictive Back:** Full edge-to-edge rendering (`enableEdgeToEdge`) with Android predictive back support (`enableOnBackInvokedCallback="true"`, `PredictiveBackHandler`, and `predictivePop*` transitions).

### Data, Caching and AniList Rate-Limit Efficiency
- **Multi-Layer Caching:** Combines Apollo's normalized memory cache, Room disk persistence, and TTL-gated in-memory caches (library, media details, community feeds, and airing schedules) so screens render immediately and degrade cleanly offline.
- **Combined GraphQL Queries:** Consolidates startup and hub requests (e.g., viewer profile + anime/manga libraries + unread count + `activityMergeTime` in a single GraphQL round trip, multi-section Explore hub, combined friend stories) to stay well within AniList's rate limits.
- **Rate-Limit Guardrails:** `AniListAuthInterceptor` monitors `X-RateLimit-Remaining`, `Retry-After`, and `HTTP 429` responses to enforce cooldown backoff and serve cached fallbacks automatically.
- **Debounced and Offline-Queued Mutations:**
  - `LikeToggleDebouncer` (2.5s coalesce window) and `DebouncedFavoriteController` (350ms settle + flush-on-clear) collapse rapid taps and emit zero network requests if toggled back to the server baseline.
  - Rapid `+1` progress increments debounce (650ms) and respect AniList's `activityMergeTime` via range-anchor commits.
  - Failed or offline list mutations persist in Room (`PendingMutationEntity`) and retry automatically via `SyncMutationsWorker` once network connectivity is restored.
- **Native Markup Rendering:** `MarkupParser` parses AniList Markdown and sanitized HTML via Jsoup into Compose `AnnotatedString` and structured block components, thereby avoiding heavy `WebView` instances inside scrolling feeds.

---

## Installation and Feedback

### Installing from GitHub Releases
1. Open the [**Latest Release**](https://github.com/imijacika/AniLeaf/releases/latest) page and download the `.apk` file on your Android device.
2. Tap the downloaded APK and allow installation from your browser or file manager if prompted (*Install unknown apps*).
3. Launch **AniLeaf** and sign in with your AniList account via the OAuth prompt to sync your library.

### Bug Reports and Feature Requests

Found a bug or have a suggestion? You can either open a [GitHub Issue](https://github.com/imijacika/AniLeaf/issues) or email me directly at **quadleafdev@gmail.com**, whichever is easier for you.

If you're reporting a bug, including your device model, Android version, and what you were doing when it happened helps a ton (screenshots are always welcome too!).

---

## Source Code, Privacy and Disclaimer

- **Source Availability:** AniLeaf's source code is kept private in a separate repository, while this public repository is for releases and project showcase. If you are a recruiter, hiring manager, or Android engineer and would like a codebase walkthrough or temporary read access for review, feel free to reach out at **[quadleafdev@gmail.com](mailto:quadleafdev@gmail.com)**.
- **Privacy and Authentication:** Sign-in is handled through AniList's official OAuth flow via Android Custom Tabs, so AniLeaf never collects or stores your AniList password. Access tokens, cached library data, bookmarks, and drafts are stored locally on your device.
- **Unofficial Client Disclaimer:** AniLeaf is an independent, unofficial third-party client for [AniList](https://anilist.co) and is not affiliated with, endorsed by, or sponsored by AniList. All media metadata, user data, and trademarks belong to AniList and their respective owners. AniLeaf relies on AniList's public GraphQL API, is provided "as is" without warranty, and your account activity remains subject to [AniList's Terms of Service](https://anilist.co/terms) and Privacy Policy.
