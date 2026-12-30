# TubeGram Changelog

## 13.4.7 (7422)

### Added
- Integrated official Telegram Android up to **13.4.6 (7421)**: latest protocol and
  MTProto changes, tgnet scheme test refactor, twidget/nova-safe and Rust bundle
  updates, WebRTC and security fixes.

### Preserved
- TubeGram branding, `com.syd.tubegram` application id, icons, Liquid Glass UI,
  Nekogram-style features, profile ID, GitHub release updater and all other
  custom behavior.
- Note: upstream removed the standalone "Blur in chat" toggle from Chat Settings
  (blur is now controlled via Lite Mode); the Liquid Glass toggle is unaffected.

### Changed
- Bumped version to 13.4.7 (7422), based on official 13.4.6 (7421).

## 13.4.6 (7406)

### Changed
- Refreshed every app icon from the root `icon.png`: launcher icons (all densities,
  adaptive/foreground/round variants, alternate premium icons and standalone build),
  the drawer icon and the full launcher artwork.
- Notification small icon now also uses the current root `icon.png` artwork
  (mdpi/hdpi/xhdpi/xxhdpi).

## 13.4.5 (7405)

### Fixed
- Notification small icon now uses the new TubeGram icon silhouette instead of
  the old Telegram plane (all densities).

## 13.4.4 (7404)

### Added
- Integrated official Telegram Android up to **13.4.3 (7403)**: latest protocol and
  MTProto changes, media3 1.11.1, WebRTC/calls, security and compatibility fixes.
- New app icon applied to all visible launcher icons (every density, adaptive
  bitmap, round/legacy variants and standalone build).

### Preserved
- TubeGram branding, `com.syd.tubegram` application id, Liquid Glass UI,
  Nekogram-style features, GitHub release updater and all other custom behavior.

## 13.2.6 (7307)

### Added
- Numeric **ID row** on user/group/channel profiles — tap to copy.
- Automatic update notification popup from GitHub Releases (once per day).
- Horizontal **progress bar** in the APK download dialog.

### Fixed
- Liquid Glass UI now enables the required chat blur flag so the native glass
  pipeline actually activates; rebuilds visible screens when toggled.

## 13.2.5 (7306)

### Added
- **Liquid Glass UI** — new toggle in *Settings → Chat Settings → Nekogram Features*.
  Reuses Telegram's native blur3 render-node glass pipeline (real background blur on
  supported devices) for the floating bottom navigation, folder tabs, composer and
  conversation header. Chat list ActionBar receives a frosted glass surface with
  specular rim and highlight. The switch stays in sync with the existing Lite Mode
  liquid glass option.
- New reusable `LiquidGlassHelper` rendering utility with cached glass resources.

### Changed
- Bumped version to 13.2.5.

## 13.2.4 (7305)

### Added
- In-app **Check for Updates** backed by GitHub Releases (download + install APK).
- GitHub Action now publishes the signed APK to a GitHub Release on every push.
- CI build caching: Gradle build cache, SDK components, AGP cache and ccache.
- Toggle to hide your own phone number on your profile.
- **Copy ID** action in user/chat profile menu.

### Fixed
- "Hide All Chats" tab initial selection mismatch on cold start.
- Cloud language packs re-enabled so non-bundled languages (e.g. Indonesian) work.

## 13.2.3 (7304)

### Added
- Nekogram-style features: Show/Copy Message ID, Hide Forwarded Label,
  Hide Join/Leave Messages, Forward Without Quote.
- All launcher, notification and VoIP icons replaced with the new TubeGram icon.

### Changed
- Rebranded intro screen and version strings to TubeGram.
- Disabled official update checks.

## 13.2.2 (7303)

- Base upstream Telegram Android 13.2.2.
