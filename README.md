# ТЗЯПЗ | АвтоРейт — Командний хаб (ФЕ-41, команда Discovery)

Продукт: «АвтоРейт» — каталог і рейтинг автомобілів.
Demo: https://buggy.justtestit.org · Трекер дефектів: [GitHub Issues](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues)

## Команда і ролі

| ПІБ | GitHub | С1 | С2 | С3 | С4 | С5 |
|---|---|---|---|---|---|---|
| Потеряйло Вероніка | @veronica-ps | КТ | ТА | ІТ | СМ | АО |
| Баришполь Іван | @BetterCallvan (у спринтах 1–3 також @1paf1) | СМ | АО | КТ | ТА | ІТ |
| Сушинський Микола | @sushynskyimykolafe41-cmd | ІТ | СМ | АО | КТ | ТА |
| Куценко Дар'я | @krxdts | ТА | ІТ | СМ | АО | КТ |
| Рзяніна Валерія | @ceokitty | АО | КТ | ТА | ІТ | СМ |

КТ — Керівник тестування, ТА — Тест-аналітик, ІТ — Інженер з тестування, СМ — Скрам-майстер / рецензент, АО — Аудитор-опонент.

## Структура

### `docs/sprint1/` (Спринт 1 «Продукт і вимоги»)
- `product.md` — паспорт продукту, ролі, 4 бізнес-процеси.
- `backlog.md` — беклог (18 user stories, Google Sheets).
- `bpmn/` — 4 BPMN-моделі (`.drawio` + `.png`) і протокол рецензування `review.md`.
- `audit.md`, `tasks.md`, `retro.md` — акт аудиту, задачі, ретроспектива.

### `docs/sprint2/` (Спринт 2 «Аудит вимог і стратегія тестування»)
- `SRS-1.1.md` — виправлена специфікація з журналом змін.
- `test-plan.md` — план тестування (7 рівнів, 24 типи: 16 застосовних, 8 незастосовних).
- `README.md` — посилання на реєстр дефектів вимог і таблицю задач; `retro-sprint2.md` — ретроспектива.

### `docs/sprint3/` (Спринт 3 «Тест-кейси та звіти про дефекти»)
- `test-cases.xlsx` — 51 тест-кейс; `execution-log.xlsx` — журнал Run 1 і Run 2.
- `attachments/` — знімки екрана до звітів про дефекти.
- `README.md`, `audit.md`, `task-board.md`, `task-board.xlsx`, `retro.md`.
- Звіти про дефекти demo — [issues з міткою sprint:3](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues?q=label%3A%22sprint%3A3%22): BUG-002…BUG-013 = issues #1–#12.

### `qa-autorate/` (Спринт 4 «Автоматизація»)
- `README.md` — як зібрати й запустити юніт- і UI-тести, очікуваний результат.
- `src/test/java/ua/kpi/tzyapz/autorate/` — 27 юніт-тестів JUnit 5 (55 запусків); `ui/` — 11 WebDriver-тестів.
- `selenium-ide/` — сценарій Selenium IDE TC-004.
- `docs/` — матриця покриття, UI-сценарії, протокол Surefire, розділ «Автоматизація», аудит, задачі, ретро.
- Дефекти модуля — [issues з міткою module](https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1/issues?q=label%3Amodule): BUG-014…BUG-020.

### `code/modules/autorate/v2/` і `docs/sprint5/` (Спринт 5 «Регресія і звіт про якість»)
- `code/modules/autorate/v2/` — модуль autorate-module 2.0.0 від розробників.
- `.github/workflows/regression-v2.yml` — ті самі тести на v1 і v2, WebDriver на demo, порівняння.
- `docs/sprint5/regression-plan.md` — план регресії, критерії go / no-go.
- `docs/sprint5/runs/` — протоколи ручних прогонів і Selenium IDE.
- `docs/sprint5/surefire-v1/`, `surefire-v2/`, `comparison.md` — звіти Surefire і порівняння по кожному тесту.
- `docs/sprint5/regression-log.xlsx` — журнал регресії (118 кейсів); `defects-regression.md` — BUG-020 і верифікація дефектів модуля.
- `docs/sprint5/traceability-matrix.xlsx` — матриця простежуваності (42 вимоги) з метриками.
- `docs/sprint5/report/` — розділи звіту (markdown, по авторах); **`quality-report.docx` / `quality-report.pdf` — Звіт про якість продукту.**
- `docs/sprint5/review-checklist.md`, `auditor-opinion.md` — рецензія і висновок аудитора.
- `docs/sprint5/presentation.pdf` — презентація (10 слайдів).
- `docs/sprint5/retro-semester.md`, `tasks.md` — ретроспектива семестру і таблиця задач.

## Як запустити тести

Потрібні JDK 17 (Temurin) і Maven 3.9; докладно — `qa-autorate/README.md`.

```
git clone https://github.com/sushynskyimykolafe41-cmd/tzyapz-sprint-1.git
cd tzyapz-sprint-1/qa-autorate
mvn clean test                              # юніт-тести на модулі v1: Tests run: 55, Failures: 7
mvn test -DexcludedGroups=none -Dgroups=ui  # WebDriver на demo: Tests run: 11, Failures: 0
# регресія на v2: ті самі тести без змін
rm -rf ../code/modules/autorate/v2/src/test && cp -r src/test ../code/modules/autorate/v2/src/test
cd ../code/modules/autorate/v2 && mvn -q -B test   # Tests run: 55, Failures: 6
```

Те саме автоматично робить GitHub Actions «regression v1 vs v2» (`.github/workflows/regression-v2.yml`); звіти Surefire — `target/surefire-reports/`, збережені копії — `docs/sprint5/surefire-v1/`, `surefire-v2/`.

## Результат регресії v2

Рішення **no-go**: відкритий Critical BUG-006 (#5) і регресійний BUG-020 (#20). Pass rate 84,1 %, покриття вимог 83,3 %. Деталі — `docs/sprint5/quality-report.pdf`, розділ 9.
