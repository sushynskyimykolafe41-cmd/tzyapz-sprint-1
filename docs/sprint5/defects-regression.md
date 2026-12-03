# Дефекти регресії v2 · «АвтоРейт» · Спринт 5

**Склав:** Баришполь Іван (Інженер з тестування). **Дата:** 03.12.2026.
**Джерела:** `docs/sprint5/comparison.md`, звіти `docs/sprint5/surefire-v1/`, `docs/sprint5/surefire-v2/`, трекер [GitHub Issues](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues).

## 1. Регресійний дефект

Перехід «v1 passed → v2 failed» дали 3 тести; причина одна (регістр при порівнянні зі стоп-списком), тому зареєстровано один звіт.

| Bug ID | Issue | Тести | Вимога | Severity | Priority | Статус |
|---|---|---|---|---|---|---|
| BUG-020 | [#20](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/20) | `VoteValidatorTest.validate_stopWordRejected(String)[2]`, `[3]`; `VoteValidatorTest.customStopList_replacesDefaultAndRejectsNull` | BL-80 | Major | P2 | new |

### BUG-020: регресія v2 — VoteValidator: стоп-слово великими літерами не відхиляється (BL-80)

**Bug ID:** BUG-020 · **Severity:** Major · **Priority:** P2
**Linked:** test `VoteValidatorTest#validate_stopWordRejected` [2] «Це SPAM!», [3] «дешеве Казино тут»; `VoteValidatorTest#customStopList_replacesDefaultAndRejectsNull`; requirement BL-80; component autorate-module 2.0.0 (v2).

**Description.** Регресія v2. За BL-80 коментар, що містить окреме слово зі стоп-списку, відхиляється з повідомленням «недопустиме слово», порівняння без урахування регістру. У v2 стоп-слово, написане великими або змішаними літерами («SPAM», «Казино», «LADA» з власного стоп-списку), не розпізнається, і коментар приймається. Стоп-слова малими літерами («spam») відхиляються, як і раніше. На v1 ці самі три тести проходили — дефект з'явився у версії 2.
Severity Major: порушено правило модерації BL-80 — спам і реклама казино, написані великими літерами, потрапляють у публічні коментарі; обійти фільтр можна простим Caps Lock.
Priority P2: регресія відносно v1 блокує рішення go (критерій K4 плану регресії) і має бути виправлена до випуску; виконання інших кейсів не блокує.

**Preconditions.** Репозиторій https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1, тека `code/modules/autorate/v2` (autorate-module 2.0.0). Тести спринта 4 скопійовано без змін із `qa-autorate/src/test`. JDK 17, Maven 3.9.

**Steps to reproduce.**
1. Скопіювати теку `qa-autorate/src/test` у `code/modules/autorate/v2/src/test` (так само робить робочий процес «regression v1 vs v2»).
2. `cd code/modules/autorate/v2`
3. `mvn test -Dtest=VoteValidatorTest`
4. Тест [2] викликає `validator.validate("u1", "m1", 3, "Це SPAM!", List.of())`, тест [3] — те саме з коментарем «дешеве Казино тут»; `customStopList_replacesDefaultAndRejectsNull` викликає `new VoteValidator(List.of("Lada")).containsStopWord("моя LADA")`.

**Actual result.** v2: перелік порушень порожній `[]` — коментарі «Це SPAM!» і «дешеве Казино тут» приймаються; `containsStopWord("моя LADA")` повертає false. Surefire v2: `VoteValidatorTest — Tests run: 18, Failures: 3`, повідомлення `Отримано: [] ==> expected: <true> but was: <false>`. Ті самі тести на v1 — passed (усі три): `docs/sprint5/surefire-v1/`.

**Expected result.** За BL-80 (без урахування регістру): для «Це SPAM!» і «дешеве Казино тут» перелік порушень містить «недопустиме слово»; для стоп-списку `["Lada"]` виклик `containsStopWord("моя LADA")` повертає true.

**Environment.** autorate-module 2.0.0 (v2); JDK 17 (Temurin), Maven 3.9, JUnit 5.10.2, Surefire 3.2.5; GitHub Actions, робочий процес «regression v1 vs v2».

**Attachments.**
- Звіт Surefire v2: `docs/sprint5/surefire-v2/ua.kpi.tzyapz.autorate.VoteValidatorTest.txt`
- Звіт Surefire v1 (ті самі тести — passed): `docs/sprint5/surefire-v1/ua.kpi.tzyapz.autorate.VoteValidatorTest.txt`
- Порівняння v1 → v2 по кожному тесту: `docs/sprint5/comparison.md`

**Reporter:** Баришполь Іван, 03.12.2026 · **Status:** New · **Reviewer:** Куценко Дарʼя (крок S5-07).

## 2. Верифікація дефектів модуля v1 на v2

| Дефект | Issue | Тест | v1 | v2 | Статус після верифікації |
|---|---|---|---|---|---|
| BUG-014 | [#13](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/13) | `RatingAggregatorTest.average_roundsHalfUpToOneDecimal` | failed | passed | closed (verified) |
| BUG-015 | [#16](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/16) | `RatingAggregatorTest.topN_includesOnlyModelsWithEnoughVotes(int, boolean)[2]` | failed | failed | reopened |
| BUG-016 | [#18](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/18) | `VoteValidatorTest.validate_voteForAnotherModelAccepted` | failed | passed | closed (verified) |
| BUG-017 | [#17](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/17) | `VoteValidatorTest.validate_boundaryRatingAccepted(int)[2]` | failed | passed | closed (verified) |
| BUG-018 | [#14](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/14) | `ModelSearchTest.search_blankQueryReturnsEmpty(String)[1]`, `[2]` | failed | failed | reopened |
| BUG-019 | [#15](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues/15) | `ModelSearchTest.sortByRating_descendingThenByFullName` | failed | passed | closed (verified) |

Номер issue і номер BUG не збігаються — завжди звіряйте за заголовком issue.
