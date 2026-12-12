# Qiri+ Official Releases & 3D Vehicle Models

This public repository hosts:

1. **Latest Official Qiri+ App Releases** (GitHub Releases rolling tags `qiriplus-latest` and `qiriplus-beta`):
   - Only the current latest signed builds are kept downloadable.
   - Older versioned releases and stale assets are automatically purged on every CI release so outdated packages cannot be downloaded.
   - APK/IPA binaries are never committed to Git history.
2. **Release Metadata & Forced-Update Manifest (`releases/manifest.json`)**:
   - Tracks per-platform (`android`, `ios`) and per-channel (`stable`, `beta`) `latest` build metadata (`versionName`, `versionCode`, `sha256`, `fileSize`, `downloadUrl`, `changelog`, `publishedAt`).
   - Controls forced vs. optional updates via `(minSupportedVersionName, minSupportedVersionCode)` tuple comparison (SemVer `versionName` compared first, tie-broken by `versionCode`; any client older than the minimum supported tuple must force-update directly to `latest`, while newer clients receive an optional update prompt) and optional `forceUpdateNotice`.
   - Automatically updated by CI workflows on each release without committing binaries.
3. **3D Vehicle Models (`models/`)**:
   - Served via jsDelivr / Fastly / GitHub Raw (`models/manifest.json` + `.glb` vehicle models).
   - Pull Requests adding new Chery-family `.glb` models following the `qiri_*` rig specification are welcome.
