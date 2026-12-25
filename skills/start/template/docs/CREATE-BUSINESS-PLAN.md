# Маршрут: от идеи к продукту

Файл состояния маршрута. Порядок шагов и правила — в [SYSTEM.md](../SYSTEM.md). Ведёт Claude; итог каждого шага записывается только после подтверждения основателей.

**Шаг 0 не пройден:** вводные вопросы ниже ещё не заданы. Задавать по одному, по вступлению навыка `create-business`.

## Context

**Начато:** ‹дата›. Рамку задаёт: ‹кто›.

Пометки: **факт** — случай из жизни или источник; **гипотеза** — предположение, не проверено.

| Вопрос | Ответ основателей |
|---|---|
| Идея в одной-двух фразах | |
| Мотив основателя | |
| Кто клиент | |
| Как клиент обходится сейчас | |
| Доступ к людям: с кем можно поговорить | |
| Свидетельства: что уже известно из жизни, были ли интервью | |
| Стороны: одна или две | |
| Продукт платный или бесплатный для клиента | |
| Время основателей в неделю | |
| Срок решения «делать / менять / стоп» | |
| Готовый продукт | |

**Гипотезы основателей (не проверены):**

**Наблюдения Claude:**

**Идеи по продукту — не разбираются до шага 5:**

## Phase Status

Если сторон две, шаги 1–5 ведутся отдельными строками для каждой.

| Шаг | Навык | Статус | Итог | Дата |
|---|---|---|---|---|
| 0 Вводные вопросы | create-business | pending | этот файл | |
| 1 Потребитель: сегменты и портрет | proto-persona | pending | PERSONAS.md | |
| 2 Задача клиента и чем обходится | jobs-to-be-done | pending | CUSTOMER.md | |
| 3 Боль | problem-framing-canvas, problem-statement | pending | формулировка боли | |
| 4 Разговоры с людьми — ВОРОТА | ent-interview-prep, mom-test, ent-interview-debrief | pending | журнал интервью, вердикт | |
| 5 Связка клиент — боль — продукт | ent-value-hypothesis-builder, opportunity-solution-tree | pending | связка | |
| 6 Две стороны вместе | cold-start-problem | pending | STRATEGY.md | |
| 7 Размер рынка | tam-sam-som-calculator | pending | оценка | |
| 8 Конкуренты и наше место | competitive-matrix, obviously-awesome | pending | POSITIONING.md | |
| 9 Допущения и дешёвые пробы | assumption-mapping, pol-probe-advisor | pending | EXPERIMENTS.md | |
| 10 Самый маленький первый вариант | lean-startup, ent-mvp-scoper | pending | PRODUCT.md | |
| 11 Стратегия | good-strategy-bad-strategy | pending | STRATEGY.md | |
| 12 Деньги | ent-unit-econ-check, monetizing-innovation | pending | варианты дохода | |
| 13 Плацдарм и каналы | crossing-the-chasm, acquisition-channel-advisor | pending | STRATEGY.md | |
| 14 Метрики | lean-analytics | pending | METRICS.md | |

Statuses: pending · in-progress · awaiting-evidence · done · deferred: <reason> · skipped: <reason>

## Key Decisions

| Date | Phase | Decision | Rationale |
|---|---|---|---|

## Открытые вопросы

## Next Actions

- [ ] Шаг 0: вводные вопросы
