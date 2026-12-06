## 5. Дефекти

**Джерела:** Досьє v3, v4; GitHub Issues (https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues), стан на 03.12.2026. Шаблон звіту — `.github/ISSUE_TEMPLATE/bug_report.md`; мітки `severity:*`, `priority:*`, `status:*`, `sprint:*`, `module`, `regression`.

Таблиця 11. Реєстр дефектів demo і модуля (19)

| Bug ID | Issue | Де | Кейс / тест | Вимога | Severity | Priority | Статус |
|---|---|---|---|---|---|---|---|
| BUG-002 | [#1](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/1) | demo | TC-012 | F-30 | Major | P3 | open |
| BUG-003 | [#2](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/2) | demo | TC-018 | F-50 | Major | P3 | open |
| BUG-004 | [#3](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/3) | demo | TC-023 | F-70 | Normal | P3 | open |
| BUG-005 | [#4](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/4) | demo | TC-026 | F-80 | Minor | P3 | open |
| BUG-006 | [#5](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/5) | demo | TC-027 | GUI-80 | Critical | P2 | open |
| BUG-007 | [#6](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/6) | demo | TC-030 | F-90 | Normal | P3 | open |
| BUG-008 | [#7](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/7) | demo | TC-034 | F-140 | Normal | P3 | open |
| BUG-009 | [#8](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/8) | demo | TC-035 | F-140 | Normal | P3 | open |
| BUG-010 | [#9](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/9) | demo | TC-036 | F-140 | Minor | P3 | open |
| BUG-011 | [#10](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/10) | demo | TC-039 | GUI-10 | Normal | P3 | open |
| BUG-012 | [#11](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/11) | demo | TC-043 | F-110 | Major | P3 | open |
| BUG-013 | [#12](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/12) | demo | TC-010 | F-30 | Normal | P3 | open |
| BUG-014 | [#13](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/13) | модуль | RatingAggregatorTest.average_roundsHalfUpToOneDecimal | BL-10 | Normal | P2 | closed |
| BUG-015 | [#16](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/16) | модуль | RatingAggregatorTest.topN_includesOnlyModelsWithEnoughVotes[2] | BL-20 | Major | P2 | reopened |
| BUG-016 | [#18](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/18) | модуль | VoteValidatorTest.validate_voteForAnotherModelAccepted | BL-30 | Critical | P1 | closed |
| BUG-017 | [#17](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/17) | модуль | VoteValidatorTest.validate_boundaryRatingAccepted[2] | BL-40 | Major | P1 | closed |
| BUG-018 | [#14](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/14) | модуль | ModelSearchTest.search_blankQueryReturnsEmpty[1], [2] | BL-60 | Minor | P3 | reopened |
| BUG-019 | [#15](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/15) | модуль | ModelSearchTest.sortByRating_descendingThenByFullName | BL-70 | Major | P2 | closed |
| BUG-020 | [#20](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/20) | модуль | VoteValidatorTest.validate_stopWordRejected[2], [3] | BL-80 | Major | P2 | new |

Нумерація: BUG-ID і номер issue не збігаються (BUG-002…BUG-013 — issues #1–#12; дефекти модуля мають issues #13–#18 у порядку реєстрації). BUG-001 знято після Run 2 спринта 3 (TC-011 — passed).

Таблиця 12. Розподіл за severity

| | Blocker | Critical | Major | Normal | Minor | Trivial |
|---|---|---|---|---|---|---|
| Усі (19) | 0 | 2 | 7 | 7 | 3 | 0 |
| Відкриті (15) | 0 | 1 | 5 | 6 | 3 | 0 |

Таблиця 13. Розподіл за priority

| | P1 | P2 | P3 |
|---|---|---|---|
| Усі (19) | 2 | 5 | 12 |
| Відкриті (15) | 0 | 3 | 12 |

Таблиця 14. Дефекти за розділами SRS (за первинною вимогою звіту)

| Розділ | Дефектів | Чинних вимог |
|---|---|---|
| 3. Функціональні | 10 | 15 |
| 4. Інтерфейс | 2 | 10 |
| 5. Бізнес-логіка модуля | 7 | 8 |
| 6. Продуктивність | 0 | 2 |
| 6. Захищеність | 0 | 3 |
| 6. Зручність | 0 | 2 |
| 6. Документація | 0 | 2 |

### 5.1. Показовий звіт: BUG-013 (issue #12), demo

**Bug ID:** BUG-013 · **Severity:** Normal · **Priority:** P3 · **Linked:** TC-010; F-30.
**Title:** Реєстрація: пароль довжиною 64 символи (верхня межа F-30) відхиляється з повідомленням «password is too long».
**Description:** F-30 (SRS 1.1) допускає пароль 8–64 символи з літерою і цифрою. Пароль рівно 64 символи відхиляється, обліковий запис не створюється; пароль 65 символів відхиляється тим самим повідомленням (TC-011, passed), тобто фактична верхня межа менша за вимогу.
**Preconditions:** логін `tzfe41_r10_s3` раніше не використовувався; без входу.
**Steps:** 1. Відкрити https://buggy.justtestit.org/register (нова приватна вкладка). 2. «Login» — `tzfe41_r10_s3`. 3. «First Name» — `Sixtyfour`, «Last Name» — `Test`. 4. У «Password» і «Confirm Password» вставити `Autorate2026!` і одразу 51 літеру «а» (разом 64 символи). 5. Натиснути «Register».
**Actual:** під формою червоний блок «password is too long»; обліковий запис не створено.
**Expected:** за F-30 пароль 64 символи валідний: повідомлення про успішну реєстрацію, форма очищена (F-20).
**Environment:** demo, стан 05.11.2026; Safari, iPhone (iOS). **Attachment:** `BUG-013-1.png`.
**Reporter:** Рзяніна Валерія, 05.11.2026 (Run 2). **Reviewer:** Куценко Дарʼя, 06.11.2026. **Регресія v2:** відтворюється (Баришполь І., 29.11.2026), status: open.

### 5.2. Показовий звіт: BUG-018 (issue #14), модуль — reopened

**Bug ID:** BUG-018 · **Severity:** Minor · **Priority:** P3 · **Linked:** `ModelSearchTest#search_blankQueryReturnsEmpty`; BL-60.
**Title:** ModelSearch.search: порожній або пробільний запит повертає весь каталог замість порожнього результату.
**Steps:** `cd qa-autorate` → `mvn test -Dtest=ModelSearchTest#search_blankQueryReturnsEmpty`; тест викликає `search.search("", catalog)` і `search.search("   ", catalog)` (каталог — 4 моделі).
**Actual (v1 і v2):** повертається список із 4 моделей; Surefire: `Очікувався порожній результат, отримано моделей: 4`.
**Expected:** за BL-60 для запиту `""` і `"   "` — порожній список.
**Reporter:** Куценко Дарʼя, 11.11.2026. **Reviewer:** Потеряйло Вероніка, 13.11.2026. **Статус:** fixed (22.11, передано v2) → **reopened** (03.12.2026, Баришполь І.): на v2 той самий фактичний результат.

### 5.3. Показовий звіт: BUG-020 (issue #20), регресія v2

**Bug ID:** BUG-020 · **Severity:** Major · **Priority:** P2 · **Linked:** `VoteValidatorTest#validate_stopWordRejected` [2] «Це SPAM!», [3] «дешеве Казино тут»; `VoteValidatorTest#customStopList_replacesDefaultAndRejectsNull`; BL-80; autorate-module 2.0.0.
**Description:** за BL-80 коментар, що містить окреме слово зі стоп-списку, відхиляється повідомленням «недопустиме слово», порівняння без урахування регістру. У v2 стоп-слово великими або змішаними літерами («SPAM», «Казино», «LADA» з власного списку) не розпізнається, і коментар приймається; малими літерами відхиляється, як і раніше. На v1 ці три тести проходили. Major: спам і реклама казино великими літерами потрапляють у публічні коментарі. P2: регресія блокує рішення go (критерій K4).
**Steps:** 1. Скопіювати `qa-autorate/src/test` у `code/modules/autorate/v2/src/test`. 2. `cd code/modules/autorate/v2`. 3. `mvn test -Dtest=VoteValidatorTest`.
**Actual:** перелік порушень порожній `[]`; `containsStopWord("моя LADA")` повертає false. Surefire v2: `VoteValidatorTest — Tests run: 18, Failures: 3`.
**Expected:** для «Це SPAM!» і «дешеве Казино тут» перелік порушень містить «недопустиме слово»; для списку `["Lada"]` `containsStopWord("моя LADA")` повертає true.
**Attachments:** `docs/sprint5/surefire-v2/ua.kpi.tzyapz.autorate.VoteValidatorTest.txt`, `docs/sprint5/comparison.md`.
**Reporter:** Баришполь Іван, 03.12.2026. **Reviewer:** Куценко Дарʼя, 03.12.2026. **Статус:** new.
