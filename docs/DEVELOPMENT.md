# Development guide

[English README](../README.md) · [Türkçe README](../README.tr.md)

## Environment and builds

The repository CI selects Flutter 3.44.9 and JDK 17. Install Flutter and the Android development tools on your own machine, then use `flutter doctor` to inspect the environment. No maintainer-specific home directory or preconfigured PATH is required by these instructions.

```sh
flutter pub get
flutter run --debug
flutter build apk --debug
```

For a release build, copy `android/key.properties.example` to `android/key.properties` and configure your own private signing key. Keep both the configuration and key outside version control. Release tasks deliberately fail when this file is missing. A successful debug build is not a signed-release or device-test result.

## Validation

```sh
flutter analyze --fatal-infos
python -B content/tools/14_validate_db.py
python -B -m unittest discover -s content/tools/tests -p "test_*.py"
flutter test
```

Use [TEST.md](../TEST.md) for device scenarios and [the recorded baseline](../codex_reports/17_FINAL_VALIDATION_AND_RELEASE_BASELINE.md) for historical results and environment skips. Review a change with tests appropriate to the affected behavior. Device audio, WebView and lifecycle behavior need device testing.

## Content pipeline

The learning database is already included. Rebuilding it is not required to launch the app.

[DATA_PIPELINE.md](../DATA_PIPELINE.md) documents source acquisition and transformation. The pipeline uses Python's standard library. Source downloads can be large, and their working paths and licensing assumptions must be reviewed before running acquisition steps. The `content/tools/` directory contains source probes, ingestion, translation and editorial overrides, conjugation processing, database construction and validation.

Keep `assets/db/content.db`, `assets/db/content.version` and `lib/data/content_version.dart` consistent when intentionally publishing a new corpus. Preserve source attribution and inspect [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).

## Motion and visual system

- `lib/motion/motion_tokens.dart` centralizes animation durations, curves, springs and swipe thresholds.
- `lib/ui/game_ui.dart` contains shared surfaces, level badges and reward presentation.
- `lib/app/theme.dart` defines level colors.
- Companion customization and motion are implemented in the domain, game feature and UI modules.

The in-app reduced-motion setting and animation-speed control should be respected by new UI. Profile on an actual target phone with `flutter run --profile` before making performance claims.

## Data boundaries

Keep personal progress databases, lexical caches, backup exports, build outputs and signing material out of commits. Online enrichment is supplementary to the bundled learning corpus. Changes must preserve offline core navigation and progress integrity.
