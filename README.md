French Learning App helps you practice French with vocabulary cards, short lessons, stories and quizzes.

<h1 align="center">French Learning App</h1>

<p align="center"><strong>A little French. A little progress. Every day.</strong></p>
<p align="center">An Android learning app built with Flutter, combining French vocabulary, conjugation and grammar with a playful learning journey.</p>

<p align="center">
  <strong>English</strong> · <a href="README.tr.md">Türkçe</a><br />
  <a href="#run-on-android"><strong>Run on Android</strong></a> ·
  <a href="docs/DEVELOPMENT.md">Development guide</a> ·
  <a href="TEST.md">Device testing guide</a>
</p>

---

Practice with swipeable cards, explore branching stories, build French sentences and revisit what you have learned through spaced repetition. A bundled SQLite database keeps the core learning experience available offline, while optional dictionary enrichment and song playback connect to online services.

**This is an Android development project with a Turkish interface and French learning content.** The installed application currently uses the name FrenchApp. The package version is `0.1.0+1`. There is currently no downloadable GitHub Release. English and Turkish README files describe the project, and much of the detailed project documentation is Turkish.

## Run on Android

| Requirement | Project configuration |
| --- | --- |
| Flutter | 3.44.9 in the repository CI workflow |
| Dart | `>=3.4.0 <4.0.0` in `pubspec.yaml` |
| Android tools | JDK 17, Android SDK and a configured device or emulator |
| Content | Bundled `assets/db/content.db` and its version marker |
| Connectivity | Needed for dependency installation, online enrichment and streamed songs |

```sh
git clone https://github.com/ArdaHFO/french-learning-app.git
cd french-learning-app
flutter pub get
flutter run --debug
```

Select your level or take the placement test, then start a vocabulary session or open the learning journey. A local debug APK can be built with `flutter build apk --debug`. The output is `build/app/outputs/flutter-apk/app-debug.apk`.

Release builds require your own private signing configuration. The Android build deliberately stops if release signing is missing. See the [development guide](docs/DEVELOPMENT.md).

## Inside the app

- **Vocabulary that comes back at the right time.** Swipe sessions, spaced repetition, difficult-word and starred decks, themes and idioms.
- **Conjugation in context.** Tense selection, conjugation tables and a dedicated reflexive-verb practice arena.
- **Grammar from A1 to C2.** Nineteen lessons, with links into related practice.
- **A journey with variety.** Branching stories, sentence construction, a station-based quiz map and free quiz sessions.
- **Listening and songs.** Device text-to-speech, story listening modes and online song activities. Internet videos and recordings are not embedded in the APK.
- **Progress you can keep.** Local progress, streaks, XP, coins, achievements, companion customization and backup/restore.
- **A connected dictionary.** French–Turkish search, accent-insensitive matching, word families and optional online lexical detail.

The existing content inventory reports 15,423 entries including 128 idioms, 17,832 example sentences, 2,698 verbs and 121,354 conjugation rows. These describe the bundled corpus, not a claim that every entry has been manually reviewed.

## Learning and data

| Area | How it works |
| --- | --- |
| Core content | Read from the bundled SQLite database |
| Learning progress | Stored locally in `progress.db` |
| Backups | Include learning progress and the game profile |
| Dictionary enrichment | Optional network lookup with a separate cache |
| Speech and media | Device TTS and external playback services |

Core learning is designed to remain usable when enrichment is unavailable. Dictionary-only or weakly verified translations are kept out of the learning, journey and quiz pools according to the repository's content-safety rules. Use the card's flag action to record content that needs review.

## Validation and current limits

The [recorded validation baseline dated 27 September 2026](codex_reports/17_FINAL_VALIDATION_AND_RELEASE_BASELINE.md) reports 304 passing Flutter tests, 86 Python tests with 10 environment-related skips, analyzer and content-validator passes, and a successful debug APK build. Those are historical results for the candidate identified in that report. They were not rerun for this documentation update.

The [quality workflow](.github/workflows/quality.yml) defines analyzer, database, Python and Flutter checks. Desktop tests do not establish physical-device behavior for TTS, audio focus, YouTube/WebView or sudden process termination.

Content review is incomplete, especially at higher levels. Theme assignments and some idiom translations remain coarse. Notifications are not implemented. No Play Store or release-signed distribution is claimed.

## Project map

```text
lib/app/            Application state, theme and navigation
lib/features/       Vocabulary, verbs, grammar, stories, songs and progress
lib/domain/         Learning models and spaced-repetition rules
lib/data/           SQLite repositories, persistence and backup
lib/services/       Speech and optional lexical enrichment
lib/motion/, lib/ui/ Shared motion and visual components
assets/db/          Bundled learning database and version marker
content/            Grammar, editorial overrides, pipeline and data reports
test/               Flutter tests
codex_reports/      Historical audits and validation evidence
```

## Documentation and contributions

- [Development and builds](docs/DEVELOPMENT.md)
- [Device testing](TEST.md)
- [Product and technical plan](PLAN.md)
- [Content pipeline](DATA_PIPELINE.md) · [Content reports](content/reports/)
- [Completed-work report](codex_reports/MASTER_COMPLETION_REPORT.md)

For a bug report, include the app version, device, Android version and exact steps. For a learning-content issue, include the word or lesson and the problematic text. Keep changes focused and preserve the bundled database, version markers and attribution unless the change explicitly concerns the content pipeline.

## License and credits

Project code is available under the [MIT license](LICENSE). Learning data, recordings and other third-party material have their own terms. Read [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), including the documented restrictions around FLELex, before redistributing content. Code licensing does not replace those source-specific terms.
