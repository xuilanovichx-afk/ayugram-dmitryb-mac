# AyuGram — сборка Dmitry B (macOS)

Сборка macOS (Apple Silicon, arm64) на GitHub Actions: берётся AyuGram (коммит `AYUGRAM_SHA`),
накладываются `patches/ayugram.patch` и `patches/lib_ui.patch`.

Первая сборка библиотек долгая. Если шаг «Libraries» не успел за один запуск,
кэш сохраняется и следующий запуск продолжает с того же места.

Готовое приложение: Actions → последний запуск → Artifacts → AyuGram-macos-arm64.
Приложение без подписи Apple: при первом запуске — правый клик → «Открыть»
или `xattr -cr /Applications/AyuGram.app`.
