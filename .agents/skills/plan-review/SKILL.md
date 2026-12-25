---
name: plan-review
description: "Review an implementation plan with fresh context before the user reads it (EPCC plan gate). Use when a non-trivial task plan is ready and must be checked for gaps, contradictions with the code and unverifiable steps."
---

# Процедура: рецензия плана свежим контекстом

Когда: перед тем как показать пользователю план нетривиальной задачи (EPCC, фаза Plan).
Цель — снять механические ошибки до чтения пользователем; выбор подхода и скрытые ограничения
остаются за пользователем.

## Как запускать

- Сабагент (`task`, тип `explore`) в **свежем контексте**: на вход — текст задачи и план
  (или путь `docs/plans/…`), доступ к репозиторию.
- **Read-only**: план не переписывает, код не меняет, git не меняет — возвращает список замечаний.
- Автор вносит замечания, с которыми согласен; отклонённые кратко называет пользователю.

## Чек-лист (Sotto)

1. **Сверка с кодом**: упомянутые классы/методы/файлы/тесты реально существуют; нет
   противоречий с текущей реализацией; учитывает C++20 / Qt 6 Widgets (QML не используется).
2. **Инварианты `AGENTS.md`/`RULES.md`** — план их не ломает:
   - **две сборки**: Whisper-only и с sherpa-onnx; sherpa-код только под `SOTTO_HAVE_SHERPA`
     (`src/core/sherpaengine.cpp`), не ломать `-DSOTTO_REQUIRE_SHERPA=ON`;
   - **i18n**: каждая строка UI по-английски в коде (`tr`, `QT_TR_NOOP`,
     `QCoreApplication::translate`) и имеет русскую запись в таблице `src/core/i18n.cpp`;
     ctest `translations` падает и на пропущенной, и на неиспользуемой записи;
   - **приватность**: никогда не записывать без запуска пользователем, никогда не писать аудио
     на диск, сеть — только явное скачивание моделей; на Wayland — порталы, без root-помощников;
   - **модели**: новым скачиваемым моделям нужны точные byte size и SHA-256 по каждому файлу в
     `Models::catalog()` (`src/core/models.cpp`); пины зависимостей — sherpa-onnx 1.13.8,
     whisper.cpp 1.9.5;
   - **версия** в пяти местах (`CMakeLists.txt`, `packaging/arch/PKGBUILD`,
     `packaging/rpm/sotto.spec`, заголовок `CHANGELOG.md`, `metainfo.xml`), тег `vX.Y.Z`;
   - **сборка warning-clean**: `-Wall -Wextra -Wpedantic`, `SOTTO_WERROR=ON`,
     `QT_NO_CAST_FROM_BYTEARRAY`; `QStringLiteral`/explicit `QString::fromUtf8`, никаких
     неявных `QByteArray`→`QString`;
   - **новый движок**: наследник `Engine` (`src/core/engine.h`), диспетчер в `Engine::load`,
     метаданные в `Models::catalog()`;
   - **конфиг**: настройки — через `Config` (`src/core/config.cpp`, QSettings), а не напрямую
     в виджетах; при новых ключах — разумный дефолт в `config.cpp`;
   - **термины**: план использует канонические имена из `GLOSSARY.md`; новые/изменённые
     термины явно предложены пользователю и отражены в обновлении словаря.
3. **Слои и полнота**: `src/core` → `src/system` → `src/gui`/`src/cli.cpp`, `resources/`,
   тесты (`tests/`), инструменты (`tools/`), упаковка (`packaging/`), доки. Ничего не забыто
   (обе конфигурации сборки, i18n, `CHANGELOG.md`, `README.md`, `README.ru.md`,
   `docs/wiki/{en,ru}/`, `GLOSSARY.md`, ADR). Если есть спецификация (`docs/specs/`,
   `docs/plans/`): план соответствует её требованиям и границам, покрывает сквозную
   проверку; открытые вопросы не выданы за решённые.
4. **Проверяемость**: у ключевых шагов — понятная проверка/способ убедиться (ctest:
   `endpointer`, `cli-version`, `translations`; сборка с `SOTTO_WERROR=ON`; Whisper-only и
   sherpa; CLI smoke `QT_QPA_PLATFORM=offscreen build/sotto --version`). Если проверки нет —
   отметить, но это не жёсткий блокер (см. `RULES.md`).
5. **Совместимость и платформы**: Qt 6.5+; Linux-десктопы (KDE, GNOME, COSMIC) и
   tiling-композиторы (niri/Hyprland/sway), Wayland/X11; порталы вместо root; английский и
   русский интерфейс; светлая/тёмная тема.
6. **Документирование**: что обновить (`AGENTS.md` в рамках бюджета ≤ ~20 КБ, `CHANGELOG.md`,
   `README.md`, `README.ru.md`, `docs/wiki/{en,ru}/`, `GLOSSARY.md`, ADR, `## Итог` в плане);
   ссылки без номеров строк.
7. **Риски и границы**: совместимость конфига/формата моделей/CLI, откат, лишний скоуп
   (YAGNI); план не превратился в пошаговую инструкцию (преждевременная спецификация).

## Формат ответа

≤ ~20 строк, по приоритету, с привязкой к разделу плана или файлу:

- `[BLOCKER]` — противоречие коду/инварианту, забытый слой;
- `[FIX]` — пробел/неточность, стоит поправить;
- `[NIT]` — мелочь.

Если замечаний нет — так и написать одной строкой.
