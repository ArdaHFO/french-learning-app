French Learning App helps you study French with vocabulary cards, conjugation exercises, stories and quizzes.

<h1 align="center">French Learning App</h1>

<p align="center">
  <strong>English</strong> · <a href="README.tr.md">Türkçe</a><br />
  <a href="#run-on-android">Run on Android</a> ·
  <a href="docs/DEVELOPMENT.md">Development guide</a> ·
  <a href="TEST.md">Device testing</a>
</p>

The app has a Turkish interface and keeps its French learning content in a bundled SQLite database. Vocabulary practice, lessons and quizzes work offline. Dictionary enrichment and song playback use online services.

This is a Flutter Android project, currently version **`0.1.0+1`**. It appears on the device as **FrenchApp**. There is no downloadable GitHub Release yet, so you need to build it from source. Most of the detailed project documentation is in Turkish.

## Run on Android

| Requirement | Version or setup |
| --- | --- |
| Flutter | 3.44.9, as used in CI |
| Dart | `>=3.4.0 <4.0.0` |
| Android tools | JDK 17, Android SDK, and a device or emulator |
| Content | `assets/db/content.db` and its version marker, included in the repo |

```sh
git clone https://github.com/ArdaHFO/french-learning-app.git
cd french-learning-app
flutter pub get
flutter run --debug
```

Choose your level or take the placement test, then open a vocabulary session or the learning journey. Dependency installation needs an internet connection.

To make a debug APK, run `flutter build apk --debug`. The file is written to `build/app/outputs/flutter-apk/app-debug.apk`. Release builds require your own private signing configuration and stop if it is missing. See the [development guide](docs/DEVELOPMENT.md) for setup.

## What you can practice

- **Vocabulary.** Swipe through cards, review words with spaced repetition, and use difficult-word, starred, theme and idiom decks.
- **Verbs and grammar.** Choose tenses, consult conjugation tables, practice reflexive verbs, and work through 19 grammar lessons spanning A1–C2.
- **Reading and sentence building.** Follow branching stories, put sentences together, or use the station map and free quizzes.
- **Listening.** Use device text-to-speech, story listening modes and online song activities. External videos and recordings are not bundled in the APK.
- **Dictionary.** Search French–Turkish entries without having to type accents, explore word families, and optionally fetch more lexical detail online.

Progress, streaks, XP, coins, achievements and companion settings are saved locally. Backup and restore include both learning progress and the game profile.

## Content and storage

The bundled inventory contains **15,423 entries**, including **128 idioms**, **17,832 example sentences**, **2,698 verbs** and **121,354 conjugation rows**. These are corpus counts. They do not mean every entry has been manually reviewed.

Learning progress is stored in `progress.db`. Online dictionary results use a separate cache, and core practice remains available when enrichment fails. Dictionary-only and weakly verified translations are excluded from the learning, journey and quiz pools under the project's content rules. Flag a card in the app when its content needs review.

Editorial review is still incomplete, particularly at higher levels. Some theme assignments and idiom translations need further work. The [content pipeline](DATA_PIPELINE.md) and [content reports](content/reports/) describe the data and review process.

## Tests and remaining work

The [27 September 2026 validation report](codex_reports/17_FINAL_VALIDATION_AND_RELEASE_BASELINE.md) records 304 passing Flutter tests, 86 Python tests with 10 environment-related skips, successful analyzer and content checks, and a debug APK build. These results apply to the candidate recorded in that report. They have not been rerun for this README edit.

The [quality workflow](.github/workflows/quality.yml) runs analyzer, database, Python and Flutter checks. TTS, audio focus, YouTube/WebView behavior and recovery after process termination still need physical-device testing. Notifications are not implemented, and there is no Play Store or release-signed distribution.

## Code and documentation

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

See the [development guide](docs/DEVELOPMENT.md), [device testing guide](TEST.md), [project plan](PLAN.md) and [completed-work report](codex_reports/MASTER_COMPLETION_REPORT.md) for more detail.

For bugs, include the app and Android versions, device and steps to reproduce. For content corrections, include the word or lesson and the text that needs fixing. Changes to learning data should preserve its version markers and source attribution.

## License

The code uses the [MIT license](LICENSE). Learning data, recordings and other third-party material have separate terms. Read [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), including the FLELex restrictions, before redistributing content.
