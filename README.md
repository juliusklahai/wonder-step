# WonderSteps — playable web MVP

Open index.html directly for a quick local preview, or serve the folder with `python -m http.server 8000` and open http://localhost:8000. No npm installation or dependencies required. Browser speech synthesis depends on installed voices; offline voice availability varies.

## GitHub Pages
Create a repository, upload the contents of this folder (including hidden `.github`), choose Settings → Pages → GitHub Actions, then run the Deploy WonderSteps workflow or push to main. The PWA caches the app on first successful HTTPS load. Progress stays in localStorage on the device; export JSON via Progress.

## Current scope
Nine worlds, 25+ lesson selections, generated questions, illustrated emoji garden with selectable objects, spelling and syllable tiles, tracing practice, browser narration, basic arithmetic and progress tracking. Adaptive practice selects a weak subject; letter questions prioritise lower recorded accuracy. This is an MVP, not a validated curriculum or diagnostic tool. Phonics currently uses letter matching and whole-word speech, not recorded phonemes. Tracing is ungraded practice. No backend, parent PIN, native Android APK, speech recognition, or custom illustrated scenes yet. A native Kotlin/Compose Android implementation remains a separate milestone.
