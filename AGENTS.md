# AGENTS.md

**Обязательно:** прочитай `RULES.md` целиком перед любой задачей и следуй ему. При конфликте
`RULES.md` и этого файла побеждает `RULES.md`. Процесс EPCC — `docs/featureflow.md` и
`.agents/skills/`. Доменные термины — `GLOSSARY.md`; перед задачами, меняющими терминологию,
модели или UI-тексты, прочитай его.

Sotto is a C++20 / Qt 6 Linux voice-typing app built with CMake into one `sotto` binary.
Human docs: `CONTRIBUTING.md` and `docs/wiki/{en,ru}/`.

## Build and test

```sh
packaging/fetch-sherpa.sh build/sherpa            # pinned sherpa-onnx, needed for GigaAM/Parakeet
cmake -S . -B build -G Ninja -DSOTTO_WERROR=ON -DSOTTO_BUILD_TESTS=ON -DSOTTO_SHERPA_DIR=build/sherpa
cmake --build build
ctest --test-dir build --output-on-failure
```

- `whisper.cpp` is REQUIRED (`find_package(whisper)`); Qt 6.5+ needs Widgets, Multimedia, Network, DBus.
  LayerShellQt is optional, sherpa-onnx is optional. Without `SOTTO_SHERPA_DIR` you get a Whisper-only
  build; CI builds and tests both configurations, so keep both working.
- Single test: `ctest --test-dir build -R endpointer` (tests are `endpointer`, `cli-version`,
  `translations`). Tests are plain C++ `main()` programs registered in `CMakeLists.txt`, not a framework.
- CLI-only paths (`--transcribe`, `--models`, `--keybind`, `--version`, `--help`) run on
  `QCoreApplication`; on a headless host set `QT_QPA_PLATFORM=offscreen`. `SOTTO_LANG=en|ru` overrides
  the interface language.
- Code compiles with `-Wall -Wextra -Wpedantic` and `QT_NO_CAST_FROM_BYTEARRAY`; keep it warning-clean
  and use `QStringLiteral` / explicit `QString::fromUtf8`, never implicit `QByteArray`→`QString`.

## Architecture

- `src/core/`: recording, phrase detection (`endpointer`, `segmenter`, `listener`), engines
  (`engine.h`, `whisperengine`, `sherpaengine`), `transcriber`, `models`, `config` (QSettings),
  `i18n`, `text`.
- `src/system/`: desktop detection/keybindings, pasting, xdg-desktop-portal helpers, global shortcut.
- `src/gui/`: controller (`app`), indicator (`overlay`), `settingsdialog`, `uninstaller`.
  `src/cli.cpp` implements `--transcribe`, `--models`, `--keybind`.
- New engine: derive from `Engine` (`src/core/engine.h`), dispatch in `Engine::load`
  (`src/core/engine.cpp`), add model metadata in `Models::catalog()` (`src/core/models.cpp`).
  Sherpa code is compiled only with `SOTTO_HAVE_SHERPA`; keep it guarded.

## Repo-specific requirements

- Every UI string is English in code (`tr`, `QT_TR_NOOP`, `QCoreApplication::translate`) and has a
  Russian entry in the single table in `src/core/i18n.cpp`. `tools/check-translations.py` (ctest
  `translations`) fails on missing **or unused** entries.
- Privacy invariants: never record without the user starting it, never write audio to disk, no network
  except explicit model downloads. Prefer Wayland portals, no root helpers.
- New downloadable models need exact per-file byte size and SHA-256 in `src/core/models.cpp`.
  Pinned deps: sherpa-onnx 1.13.8, whisper.cpp 1.9.5.
- User-visible changes must be noted in `CHANGELOG.md`, `README.md` and `README.ru.md` (and the
  `docs/wiki/en` + `docs/wiki/ru` pages when relevant).
- The version appears in five places and the release workflow rejects mismatches: `project(sotto
  VERSION ...)` in `CMakeLists.txt`, `pkgver` in `packaging/arch/PKGBUILD`, `Version:` in
  `packaging/rpm/sotto.spec`, the `CHANGELOG.md` heading, and the `release version=` in
  `packaging/io.github.trendorin.Sotto.metainfo.xml`. A release tag must be `vX.Y.Z`.
- Packaging scripts (`packaging/arch/PKGBUILD`, `packaging/deb/build.sh`, `packaging/rpm/sotto.spec`,
  `packaging/appimage/inside.sh`) expect their own distribution and are run in CI containers; don't
  assume they run on an arbitrary host.

## Style

- `.editorconfig`: 4-space indent (2 for `yml`, `yaml`, `json`, `md`), LF, final newline, trim trailing
  whitespace.

## Workflow

- Нетривиальная задача — по EPCC (`RULES.md`, `docs/featureflow.md`, скилл `.agents/skills/epcc`):
  (Интервью → `docs/specs/` через `.agents/skills/interview`, если требования не записаны) →
  Explore → Plan (`docs/plans/`, ревью свежим сабагентом `.agents/skills/plan-review`) →
  grilling по плану (`.agents/skills/plan-grilling`) → апрув «план ок» → Code → Docs/отчёт.
  Без апрува плана код не пишется. Короткий путь — только по явной фразе пользователя
  («без процесса», «по короткому пути», «пропусти grilling»/«plan-review»); допущения
  фиксируются в плане/отчёте (`docs/featureflow.md`).
- Контекст: правила/указатели — `RULES.md`/`AGENTS.md`/`GLOSSARY.md`/`docs/`, задача —
  спека/план и пути к коду (не дампить логи/файлы), состояние — планы/ADR/handoff.
  Незаконченная фича при закрытии сессии/паузе: обновить `## Прогресс` плана и
  `.agents/skills/session-handoff` → `.scratch/handoffs/` (gitignored; `/tmp` reboot не
  переживает); фраза «подготовь handoff».
- Термины: доменный словарь — `GLOSSARY.md` (каноническое имя + «не использовать»); новые и
  изменённые термины согласуются с пользователем и вносятся сразу (скилл `domain-modeling`).
  ADR (`docs/adr/`) — только для трудно обратимых, неочевидных решений с реальным выбором
  альтернатив (`docs/adr/README.md`).
- Документация пользовательских изменений: `CHANGELOG.md`, `README.md`, `README.ru.md`,
  `docs/wiki/{en,ru}/`; архитектурные решения — ADR в `docs/adr/`.
- Git — только вручную пользователем; агенту разрешены лишь read-only команды (`status`,
  `diff`, `log`).
