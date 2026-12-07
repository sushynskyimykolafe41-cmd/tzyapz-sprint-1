## 7. Регресія

**Автор розділу:** Баришполь Іван. **Джерела:** план `docs/sprint5/regression-plan.md`, журнал `docs/sprint5/regression-log.xlsx` (шаблон 11), протоколи `docs/sprint5/runs/`, звіти `docs/sprint5/surefire-v1/`, `surefire-v2/`, порівняння `docs/sprint5/comparison.md`.

**План регресії** (`docs/sprint5/regression-plan.md`, затверджено 17.11.2026, до першого прогону): обсяг — 100 % ручних кейсів спринта 3 і 100 % автонабору спринта 4; розподіл виконавців — нижче; статуси Passed / Failed / Blocked (Skipped не використовується); критерії go / no-go K1–K5 з порогами й обґрунтуванням (розділ 9).

**Обсяг.** За планом регресії перевиконано 100 % кейсів спринта 3 і 100 % автонабору спринта 4 — 118 кейсів. Ручні кейси виконували не автор кейсів і не виконавець Run 1, щоб уникнути «ефекту автора»: TC-001…TC-026 — Баришполь Іван (29.11.2026, Firefox 160, Linux), TC-027…TC-051 — Сушинський Микола (03.12.2026, Chrome 158, Windows). Юніт- і UI-тести — GitHub Actions «regression v1 vs v2» (22.11.2026): тести спринта 4 скопійовано у v2 без змін. Selenium IDE TC-004 — Рзяніна Валерія (02.12.2026, Firefox).

Таблиця 17. Результати v1 і v2 (passed / failed / blocked / skipped)

| Тип | Кейсів | v1 | v2 |
|---|---|---|---|
| ручний | 51 | 34 / 12 / 3 / 2 | 34 / 12 / 5 |
| JUnit | 55 | 48 / 7 / 0 / 0 | 49 / 6 / 0 |
| WebDriver | 11 | 11 / 0 / 0 / 0 | 11 / 0 / 0 |
| Selenium IDE | 1 | 1 / 0 / 0 / 0 | 1 / 0 / 0 |
| **Усього** | **118** | **94 / 19 / 3 / 2** | **95 / 18 / 5** |

**Порівняння Surefire v1 / v2 по тестах, а не за підсумком.** Падінь 7 і 6 — але це різні тести: 4 тести почали проходити, 3 інші почали падати. Перевірка узгодженості: пройдених на v2 = 48 (v1) + 4 (виправлені) − 3 (регресія) = 49 = 55 − 6.

Зміни v1 → v2: без змін — 111, виправлено — 4, регресія — 3. TC-050 і TC-051 перейшли зі skipped у blocked за правилом плану (у спринті 5 Skipped не використовується): функцій F-150 і F-160 у demo немає.

Таблиця 18. Верифікація дефектів модуля

| Дефект | Issue | Тест | v1 | v2 | Статус |
|---|---|---|---|---|---|
| BUG-014 | #13 | `RatingAggregatorTest.average_roundsHalfUpToOneDecimal` | failed | passed | closed (verified) |
| BUG-016 | #18 | `VoteValidatorTest.validate_voteForAnotherModelAccepted` | failed | passed | closed (verified) |
| BUG-017 | #17 | `VoteValidatorTest.validate_boundaryRatingAccepted` [2] | failed | passed | closed (verified) |
| BUG-019 | #15 | `ModelSearchTest.sortByRating_descendingThenByFullName` | failed | passed | closed (verified) |
| BUG-015 | #16 | `RatingAggregatorTest.topN_includesOnlyModelsWithEnoughVotes` [2] | failed | failed | reopened |
| BUG-018 | #14 | `ModelSearchTest.search_blankQueryReturnsEmpty` [1], [2] | failed | failed | reopened |

Статуси Fixed поставлено 22.11.2026 після передачі v2; Verified / Reopened — 03.12.2026 за `comparison.md`; Verified → Closed затвердила Куценко Дарʼя (КТ). 03.12.2026 мітки #13–#18 спершу виставили з помилкою (номер BUG сприйнято як номер issue) і виправили того ж дня; історія змін — у timeline кожного issue.

Таблиця 19. Верифікація дефектів demo

| Дефекти | Хто перевірив | Результат | Статус |
|---|---|---|---|
| BUG-002…BUG-005, BUG-013 (#1–#4, #12) | Баришполь Іван, 29.11.2026 | усі відтворюються, фактичний результат той самий | open |
| BUG-006…BUG-012 (#5–#11) | Сушинський Микола, 03.12.2026 | усі відтворюються; BUG-006 і далі блокує TC-028, TC-029, TC-033 | open |

**Регресійний дефект.** Три тести BL-80, що проходили на v1, на v2 падають: `validate_stopWordRejected` [2] «Це SPAM!», [3] «дешеве Казино тут» і `customStopList_replacesDefaultAndRejectsNull` («моя LADA»). Причина одна — у v2 порівняння зі стоп-списком стало залежним від регістру, тому зареєстровано один звіт BUG-020 (issue #20, Major, P2, мітки `regression`, `sprint:5`), повний текст — розділ 5.3 і `docs/sprint5/defects-regression.md`.

**Підсумок журналу (шаблон 11):** усього кейсів 118; passed на v2 95 (80,5 %); виправлено дефектів 4; reopened 2; регресійних 1.

Таблиця 20. Графік регресії: план і факт (зауваження аудитора А2)

| Що | План (regression-plan.md, розд. 6) | Факт |
|---|---|---|
| План регресії | 17.11.2026 | 17.11.2026 (`d6edcb9`) |
| Модуль v2, робочий процес, прогін v1 / v2 і WebDriver | 18.11.2026 | 22.11.2026 (`56f076a`, `4da5f7a`) |
| Ручні кейси TC-001…TC-026 | 18.11.2026 | 29.11.2026 (`4c142bc`) |
| Selenium IDE TC-004 | 18.11.2026 | 02.12.2026 (`0a9ce95`) |
| Ручні кейси TC-027…TC-051 | 18.11.2026 | 03.12.2026 (`defa17c`) |
| Звіти Surefire, статуси дефектів, BUG-020 | 19.11.2026 | 03.12.2026 (`58af429`, issues #13–#18, #20) |
| Журнал, матриця, метрики, звіт, здача | 20–23.11.2026 | 03.12.2026 і пізніше (таблиця задач `docs/sprint5/tasks.md`) |

Критерії go / no-go після прогону не змінювались.
