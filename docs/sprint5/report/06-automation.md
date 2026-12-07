## 6. Автоматизація

**Автор розділу:** Баришполь Іван (Інженер з тестування, спринт 5). **Джерела:** Досьє v4 (`qa-autorate/`), робочі процеси GitHub Actions, історія комітів.

**Структура репозиторію.**

```
qa-autorate/                      автотести спринта 4 (модуль v1 + demo)
  pom.xml                         JDK 17, JUnit 5.10.2, Selenium 4.21.0, Surefire 3.2.5
  src/main/java/.../autorate/     модуль 1.0.0: RatingAggregator, VoteValidator, ModelSearch, Vote, CarModel
  src/test/java/.../autorate/     юніт-тести: RatingAggregatorTest, VoteValidatorTest, ModelSearchTest, ExampleTest
  src/test/java/.../autorate/ui/  WebDriver-тести (@Tag("ui")) + Page Object TopBar
  selenium-ide/autorate.side      сценарій Selenium IDE TC-004
  docs/                           матриця покриття, UI-сценарії, протокол Surefire, аудит, ретро
code/modules/autorate/v2/         модуль 2.0.0 від розробників (спринт 5)
.github/workflows/qa-autorate.yml     прогін юніт + UI після кожного коміту в qa-autorate/
.github/workflows/regression-v2.yml   регресія: ті самі тести на v1 і v2, WebDriver на demo, порівняння
docs/sprint5/                     звіти Surefire v1 / v2, comparison.md, протоколи, журнал, матриця, звіт
```

Таблиця 15. Що покрито автотестами

| Набір | Обсяг | Що перевіряє | Результат v1 | Результат v2 |
|---|---|---|---|---|
| Юніт-тести JUnit 5 | 27 методів команди + 3 методи `ExampleTest` = 55 запусків | BL-10…BL-80: типові, граничні і помилкові дані; очікування — з SRS, не з коду | 48 passed / 7 failed | 49 passed / 6 failed |
| UI-тести WebDriver | 11 | TC-001…TC-004, TC-006, TC-007, TC-015, TC-016, TC-021, TC-031, TC-040 | 11 passed | 11 passed |
| Selenium IDE | 1 сценарій | TC-004 (TC-031 не записано: обмеження Firefox, `qa-autorate/docs/ui-scenarios.md`) | passed | passed |

Таблиця 16. Юніт-тести за авторами (спринт 4)

| Автор | Клас | Правила | Тест-методів |
|---|---|---|---|
| Баришполь Іван | RatingAggregatorTest | BL-10 | 5 |
| Сушинський Микола | RatingAggregatorTest | BL-20 | 5 |
| Потеряйло Вероніка | VoteValidatorTest | BL-40, BL-50 | 5 |
| Рзяніна Валерія | VoteValidatorTest | BL-30, BL-80 | 6 |
| Куценко Дарʼя | ModelSearchTest | BL-60, BL-70 | 6 |

Норматив (≥ 20 юніт-тестів, ≥ 3 на особу, ≥ 8 UI-сценаріїв, ≥ 5 дефектів модуля) виконано.

**Як запустити** (докладно — `qa-autorate/README.md`; потрібні JDK 17 і Maven 3.9):

```
git clone https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1.git
cd tzyapz-sprint-1/qa-autorate
mvn clean test                              # юніт-тести на модулі v1: Tests run: 55, Failures: 7
mvn test -DexcludedGroups=none -Dgroups=ui  # WebDriver на demo: Tests run: 11, Failures: 0
# регресія на v2: скопіювати src/test у code/modules/autorate/v2/src/test, далі
cd ../code/modules/autorate/v2 && mvn -q -B test   # Tests run: 55, Failures: 6
```

**Звіт Surefire.** Спринт 4 — прогін Actions «qa-autorate tests» #16 (коміт `c84396b`, 12.11.2026): `Tests run: 55, Failures: 7`, UI `Tests run: 11, Failures: 0`. Спринт 5 — «regression v1 vs v2» (коміт `4da5f7a`, 22.11.2026): звіти в `docs/sprint5/surefire-v1/` і `surefire-v2/` (.txt і XML по кожному класу).

**Знайдені дефекти модуля.** Сім червоних тестів v1 зафіксували 6 закладених дефектів BUG-014…BUG-019 (BUG-018 падає у двох запусках параметризованого тесту). Тести не вимикали і очікування під код не підганяли, тому в спринті 5 ті самі тести перевірили виправлення (розділ 7).

**Внесок за історією комітів.** У `qa-autorate/` — 28 комітів: Рзяніна Валерія — 7 (інфраструктура, CI, `VoteValidatorTest` BL-30 / BL-80, UI-тести, Selenium IDE), Баришполь Іван — 6 (матриця покриття, UI-сценарії, `RatingAggregatorTest` BL-10), Потеряйло Вероніка — 5 (`VoteValidatorTest` BL-40 / BL-50, рецензії, таблиця задач, ретро), Сушинський Микола — 5 (`RatingAggregatorTest` BL-20, README, протокол Surefire, розділ досьє), Куценко Дарʼя — 5 (`ModelSearchTest` BL-60 / BL-70, рецензія, протокол відтворення). У спринті 5 модуль v2, робочий процес регресії і звіти Surefire закомітив Баришполь Іван; протоколи ручних прогонів — Баришполь Іван і Сушинський Микола, Selenium IDE — Рзяніна Валерія.

**Обмеження (зауваження рецензії Р2).** Звіти Surefire UI-тестів на demo в репозиторій не збережено: вони є в артефакті `sprint5-regression` прогону Actions від 22.11.2026 (коміт `4da5f7a`), а результати по кожному тесту перенесено в `docs/sprint5/comparison.md`. Коміт `58af429` зі звітами Surefire має повідомлення «Add files via upload» без ID задачі; у таблиці задач він прив'язаний до S5-04.
