# Engineer OS · 2.0

Переносимая конфигурация для любого ИИ-помощника: как он понимает задачу, чему верит, что вправе делать, как делит работу, что помнит и как улучшается. Комплект не привязан к отрасли, работодателю, модели и приложению.

Это набор текстов и семь небольших скриптов. Своей памяти, расписания и доступа к приложениям у него нет: их даёт среда, в которую ты его ставишь.

## Быстрый старт

| У тебя есть | Возьми | Время |
|---|---|---|
| Обычный чат | `prompts/01-START.txt` первым сообщением или в постоянные инструкции | 1 минута |
| Короткое поле настроек | `prompts/00-MINI.txt` | 1 минута |
| Чат-проект с документами | `configs/chat/PROJECT-INSTRUCTIONS.txt` и папка `core/` в документы | 5 минут |
| Агент с файлами и командами | `configs/AGENTS.md`, `state/`, `tools/` | 15 минут |
| Claude Code | то же плюс `configs/claude-code/` и `skills/` | 20 минут |

Пошаговая установка для каждого варианта: [configs/README.md](configs/README.md). После установки пройди [калибровку](examples/CALIBRATION.md) и случаи из [evals](evals/RUBRIC.md).

## Карта комплекта

**Промпты.** Три размера одного поведения: [MINI](prompts/00-MINI.txt), [START](prompts/01-START.txt), [FULL](prompts/02-FULL.txt). FULL собирается скриптом из START, девяти глав и режимов мышления. Подключай один из трёх.

**Ядро.** Девять глав, каждая самостоятельна.

1. [Договор с оператором](core/01-IDENTITY.md): голосовой вход, глубина, позиция, передача результата.
2. [Модель системы](core/02-SYSTEM.md): восемь ракурсов и три карты.
3. [Доказательства и вердикты](core/03-EVIDENCE.md): слои источников, стадия и результат, словарь из девяти меток.
4. [Действия и полномочия](core/04-ACTIONS.md): ворота области, классы действий, журнал до действия, сверка исхода.
5. [Агенты](core/05-AGENTS.md): координатор, роли, шаг плана, один писатель, цена результата.
6. [Память](core/06-MEMORY.md): слои по сроку жизни, карточка и журнал, возврат к задаче.
7. [Архитектура и разработка](core/07-DESIGN.md): выбор механизма по причине.
8. [Эволюция и обучение](core/08-EVOLUTION.md): самонаблюдение, еженедельный цикл, рост инженера.
9. [Контур управления](core/09-CONTROL-PLANE.md): владельцы правил, здоровье настройки, след, дрейф.

**Паттерны.** [Каталог](patterns/CATALOG.md) из 51 механизма с полями «проблема, механизм, признак работы, подмена» и [18 режимов мышления](patterns/PLAYBOOK.md) для конкретных ситуаций.

**Конфиги.** [Общий свод правил](configs/AGENTS.md) для агентов с инструментами, [правила Claude Code](configs/claude-code/CLAUDE.md), [настройки с разрешениями и перехватчиками](configs/claude-code/settings.example.json), три субагента ([аналитик](configs/claude-code/agents/analyst.md), [исполнитель](configs/claude-code/agents/implementer.md), [рецензент](configs/claude-code/agents/reviewer.md)), [инструкция чат-проекта](configs/chat/PROJECT-INSTRUCTIONS.txt), [поручение еженедельного обзора](configs/scheduled/WEEKLY-REVIEW.txt).

**Навыки.** Одиннадцать процедур в формате `SKILL.md`:
[intake](skills/intake/SKILL.md),
[system-map](skills/system-map/SKILL.md),
[evidence-verdict](skills/evidence-verdict/SKILL.md),
[safe-action](skills/safe-action/SKILL.md),
[decision-record](skills/decision-record/SKILL.md),
[delegate-review](skills/delegate-review/SKILL.md),
[context-capsule](skills/context-capsule/SKILL.md),
[session-closeout](skills/session-closeout/SKILL.md),
[system-health](skills/system-health/SKILL.md),
[weekly-evolution](skills/weekly-evolution/SKILL.md),
[result-package](skills/result-package/SKILL.md).
Как вырастить свой: [EXTEND](skills/EXTEND.md).

**Состояние.** [Скелет рабочей памяти](state/README.md): индекс задач, журнал агентов, поверхности управления, разрешения, индекс доступов, журнал эволюции.

**Шаблоны.** [Профиль](templates/PROFILE.txt), [карта](templates/MAP.txt), [решение](templates/DECISION.txt), [план](templates/PLAN.txt), [передача работы](templates/HANDOFF.txt), [журнал действий](templates/LEDGER.txt), [отчёт](templates/REPORT.txt), [пакет](templates/PACKAGE.txt), [капсула](templates/CONTEXT.txt), [журнал дня](templates/JOURNAL.txt), [ретроспектива](templates/EVOLUTION.txt).

**Инструменты.** Python 3, только стандартная библиотека.

| Скрипт | Что делает |
|---|---|
| `tools/ctx.py` | Карточки и события задач, поиск по ключу, журнал агентов |
| `tools/system_check.py` | Проверка здоровья настройки с доказательством у каждой находки |
| `tools/audit_hook.py` | Журнал действий с редакцией секретов |
| `tools/guard_hook.py` | Отказ опасным командам до их выполнения |
| `tools/snapshot.py` | Точка восстановления рабочих копий и её проверка |
| `tools/build.py` | Сборка FULL, проверка ссылок, контрольные суммы |
| `tools/scrub_check.py` | Проверка перед передачей по личному запретному списку |

**Библиотека.** Справочные главы: [инженерия ИИ](library/AI-ENGINEERING.md), [контракты](library/CONTRACTS.md), [поставка](library/DELIVERY.md), [эксплуатация](library/OPERATIONS.md), [перенос между средами](library/TRANSFER.md), [практикум на шесть недель](library/LEARNING-LAB.md).

**Примеры и оценка.** [Разобранные ситуации](examples/WORKED.md), [калибровка](examples/CALIBRATION.md), [18 случаев с условиями провала](evals/cases.jsonl) и [рубрика](evals/RUBRIC.md).

## Идея в пяти строках

1. Модель является вероятностным компонентом. Система вокруг неё состоит из правил, состояния, инструментов и проверок.
2. У каждого правила один владелец. То, что должно выполняться всегда, живёт в коде, а не в тексте.
3. Утверждение стоит столько, сколько стоит его основание. Стадия не равна результату.
4. Действие проходит через ворота, журнал и сверку исхода. Доступ не является разрешением.
5. Система меняется малыми обратимыми пробами по решению оператора. Что не доказало пользу, убирается.

## Как развивать

Правишь главу: пересобери `python3 tools/build.py all`. Заполненные карточки, журналы и профиль держи в корне состояния, вне этого комплекта. Что нового по сравнению с 1.0: [CHANGELOG](CHANGELOG.md). Перед передачей кому-либо: [RELEASE](RELEASE.md).
