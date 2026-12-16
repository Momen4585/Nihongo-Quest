# Nihongo Quest (v2.0) — 日本語クエスト

A complete, offline-ready Japanese learning studio for **Web (PWA)** and **Android (APK)** covering **Hiragana, Katakana, JLPT N5 & N4** vocabulary, kanji, grammar, listening, conjugations, spaced repetition, and calligraphy writing practice.

## What's New in v2.0
- **JLPT N5 + N4 Curriculum**: 326 vocabulary & kanji entries, 14 themed Kanji Packs (9 N5 + 5 N4), 82 example sentences, 46 kanji mnemonics, 42 grammar/particle questions, and 22 verb/adjective conjugation drills.
- **13 Drill Modes**: Added **Listening Comprehension** (audio-first), **Conjugation Trainer**, JLPT level filters (`All` / `N5` / `N4`), and **Type Answer** vs **Multiple Choice**.
- **Interactive Study Flashcards & Calligraphy Pad**: Flip cards with direct SRS rating (`Again` / `Good`), plus a velocity-sensitive brush canvas with ink swatches, genkōyōshi grid, and **Reveal & Compare** self-check mode.
- **7-Day SRS Forecast & Expanded Progression**: 10 quest levels (up to *Nihongo Master*) and 35 trophies (100% compatible with existing `nq2` backups).
- **Native Android Bridge**: Offline native Japanese Text-to-Speech (`TextToSpeech`), native haptics, Android Share Sheet backup export, automatic light/dark status-bar sync, and smart Back-button navigation.

## Building & Deploying
- **Automatic Cloud APK**: Push these updated files to `main` on GitHub and download `nihongo-quest-v2-debug-apk` from the **Actions** tab (push a tag like `v2.0.0` to auto-publish a GitHub Release).
- **Android Studio**: Open `android/` and click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
- **Mobile PWA**: Host `www/` on GitHub Pages, Netlify, or Vercel and tap **Add to Home Screen**.
