# Qiri+ Official Releases & 3D Vehicle Models

This public repository hosts:

1. **Latest Official Qiri+ App Releases** (GitHub Releases rolling tags `qiriplus-latest` and `qiriplus-beta`):
   - Only the current latest signed builds are kept downloadable.
   - Older versioned releases and stale assets are automatically purged on every CI release so outdated packages cannot be downloaded.
   - APK/IPA binaries are never committed to Git history.
2. **3D Vehicle Models (`models/`)**:
   - Served via jsDelivr / Fastly / GitHub Raw (`models/manifest.json` + `.glb` vehicle models).
   - Pull Requests adding new Chery-family `.glb` models following the `qiri_*` rig specification are welcome.
