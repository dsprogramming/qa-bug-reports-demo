# QA bug reports demo

> **In English, in one paragraph.**
> A QA engineer writes every bug from a test run in one Markdown file and files them on GitHub with one command.
> The script checks the whole file first, creates the issues in the shape of the repository's bug form, puts them on a GitHub Projects board with Status, Work type, Area and Blocked by set, links sub-issues, and skips what already exists when run again.
> This repository is the result of such a run: the [source files](bug-files/), the [issues](https://github.com/dsprogramming/qa-bug-reports-demo/issues?q=is%3Aissue) they became and the [board](https://github.com/users/dsprogramming/projects/2).
> The tools and the full guide live in the [Mobile Team Handbook](https://github.com/dsprogramming/mobile-team-handbook); the explanations below are in Ukrainian.

---

Демонстрація того, як QA-інженер заводить баги не по одному в браузері, а **з одного Markdown-файлу однією командою**.
Усе в цьому репозиторії — справжній результат запуску скриптів з [Mobile Team Handbook](https://github.com/dsprogramming/mobile-team-handbook) на живому GitHub.
Дані вигадані: застосунок «Demo Shop», тестовий акаунт і скриншот не існують.

## Зміст

1. [Що тут показано](#що-тут-показано)
2. [Подивитися за 3 хвилини](#подивитися-за-3-хвилини)
3. [Що з чого вийшло](#що-з-чого-вийшло)
4. [Як працює файл з багами](#як-працює-файл-з-багами)
5. [Що скрипт перевіряє до створення](#що-скрипт-перевіряє-до-створення)
6. [Як повторити з нуля](#як-повторити-з-нуля)
7. [Що лишається ручним і чому](#що-лишається-ручним-і-чому)
8. [Структура репозиторію](#структура-репозиторію)
9. [Посилання](#посилання)

---

## Що тут показано

Після регресу в QA набирається 10–30 багів.
Заводити їх у браузері по одному — пів дня рутини, а поля борди (статус, тип, область) потім ще проставляє тімлід.
Тут той самий результат отримано так:

```mermaid
flowchart LR
    A["📝 regression-2.3.0.md<br/>4 баги в одному файлі"] --> B["🔍 create_issues.py --dry-run<br/>перевірка всього файлу"]
    B -->|помилки з номерами рядків| A
    B -->|усе гаразд| C["🚀 create_issues.py<br/>одна команда"]
    C --> D["🐞 Issues #1–#4<br/>у формі bug.yml"]
    C --> E["📋 Борда<br/>Status · Work type · Area"]
    C --> F["📄 Звіт<br/>посилання + що вкласти вручну"]
```

| Можливість | Де подивитися |
|---|---|
| Кілька багів з одного файлу, спільні значення прогону задано один раз | [regression-2.3.0.md](bug-files/regression-2.3.0.md) → [#1](https://github.com/dsprogramming/qa-bug-reports-demo/issues/1)–[#4](https://github.com/dsprogramming/qa-bug-reports-demo/issues/4) |
| Issue має той самий вигляд, що й баг, заведений через форму в браузері | Порівняйте [#1](https://github.com/dsprogramming/qa-bug-reports-demo/issues/1) з [bug.yml](.github/ISSUE_TEMPLATE/bug.yml) |
| Поля борди проставлено одразу | [Борда](https://github.com/users/dsprogramming/projects/2) |
| Лог крешу автоматично в блоці коду | [#1](https://github.com/dsprogramming/qa-bug-reports-demo/issues/1), розділ Logs |
| Публічне посилання на картинку працює одразу, локальний файл — позначка «вкласти вручну» | [#1](https://github.com/dsprogramming/qa-bug-reports-demo/issues/1) і [#3](https://github.com/dsprogramming/qa-bug-reports-demo/issues/3) |
| Окремий баг перевизначає спільне значення (інший пристрій) | [#4](https://github.com/dsprogramming/qa-bug-reports-demo/issues/4) |
| Не лише баги: фіча без форми | [feature.md](bug-files/feature.md) → [#5](https://github.com/dsprogramming/qa-bug-reports-demo/issues/5) |
| Баг як sub-issue фічі, поле Blocked by | [sub-issue-bug.md](bug-files/sub-issue-bug.md) → [#6](https://github.com/dsprogramming/qa-bug-reports-demo/issues/6) |
| Повторний запуск не дублює issues | [report.md](bug-files/report.md), «Run 2» |

---

## Подивитися за 3 хвилини

1. **Відкрийте вхідний файл** [bug-files/regression-2.3.0.md](bug-files/regression-2.3.0.md).
   Угорі — один блок зі спільними значеннями прогону (білд, середовище, пристрій, тип і статус на борді), далі чотири баги, кожен зі своїм блоком і розділами.
   Перемкніть перегляд на **Code**: у **Preview** GitHub читає блоки `---` як звичайний Markdown і показує їх заголовками, а не так, як файл пише QA.
2. **Відкрийте, що з нього вийшло:** [#1](https://github.com/dsprogramming/qa-bug-reports-demo/issues/1).
   Усі поля форми на своїх місцях, необов'язкові порожні — як *No response*, лог у блоці коду, серйозність повністю: «Blocker — crash, data loss, cannot sign in or pay».
3. **Відкрийте борду** [QA bug reports demo](https://github.com/users/dsprogramming/projects/2): шість задач уже мають статус, тип і область, ніхто не ставив їх руками.
4. **Відкрийте [#5](https://github.com/dsprogramming/qa-bug-reports-demo/issues/5)**: внизу — sub-issue [#6](https://github.com/dsprogramming/qa-bug-reports-demo/issues/6), прив'язаний одним рядком `parent: #5` у файлі.

---

## Що з чого вийшло

| Файл | Issue | Що демонструє | Status | Work type | Area |
|---|---|---|---|---|---|
| [regression-2.3.0.md](bug-files/regression-2.3.0.md), баг 1 | [#1](https://github.com/dsprogramming/qa-bug-reports-demo/issues/1) App crashes after tapping "Place order" | Blocker, лог крешу, публічне посилання на скриншот, регресія (`last working build`) | Backlog | Bug | Catalog |
| [regression-2.3.0.md](bug-files/regression-2.3.0.md), баг 2 | [#2](https://github.com/dsprogramming/qa-bug-reports-demo/issues/2) Catalog price filter ignores the upper limit | Major, регресія, поле форми `related` з номером фічі, яку перевіряли | Backlog | Bug | Catalog |
| [regression-2.3.0.md](bug-files/regression-2.3.0.md), баг 3 | [#3](https://github.com/dsprogramming/qa-bug-reports-demo/issues/3) Promo code field has no hint | Minor, локальний скриншот: позначка в тексті й файл, вкладений вручну після запуску | Backlog | Bug | Catalog |
| [regression-2.3.0.md](bug-files/regression-2.3.0.md), баг 4 | [#4](https://github.com/dsprogramming/qa-bug-reports-demo/issues/4) Cart is empty after returning from the background | Відтворюваність `Once`, власний пристрій замість спільного | Backlog | Bug | Profile |
| [feature.md](bug-files/feature.md) | [#5](https://github.com/dsprogramming/qa-bug-reports-demo/issues/5) Pay with a saved card at checkout | Задача без форми: текст публікується як є | Ready | Feature | Catalog |
| [sub-issue-bug.md](bug-files/sub-issue-bug.md) | [#6](https://github.com/dsprogramming/qa-bug-reports-demo/issues/6) Saved card is not preselected | Sub-issue фічі #5, поле Blocked by, короткі значення `minor` і `sometimes` | Backlog | Bug | Catalog |

Повний вивід скрипта для всіх трьох запусків — у [bug-files/report.md](bug-files/report.md).

---

## Як працює файл з багами

Файл складається з блоків налаштувань між рядками `---` і тексту під ними.

```markdown
---                                   ← спільні значення: блок без title
form: bug
build: 2.3.0 (41)
environment: Dev
device: Pixel 8, Android 15
work type: Bug
status: Backlog
---

---                                   ← баг: блок з title
title: App crashes after tapping "Place order" with a saved card
severity: Blocker
reproducibility: Always
last working build: 2.2.4 (38)
area: Catalog
---

### Steps to reproduce                ← довгі поля форми — розділами
1. Open the cart.
2. Tap "Checkout".

### Expected
The order confirmation screen opens.

### Actual
The app closes.
```

| Що | Як |
|---|---|
| Поля бага | Ті самі, що у формі [bug.yml](.github/ISSUE_TEMPLATE/bug.yml): короткі — рядком у блоці, довгі — розділом `### Назва поля` |
| Обов'язкові поля і значення списків | Скрипт читає з самої форми, тож нове поле досить додати в `bug.yml` |
| Поля борди | `status`, `work type`, `area`, `blocked by` |
| Інше | `labels`, `assignees`, `parent` (sub-issue) |
| Значення окремого бага | Перекривають спільні; лейбли й виконавці додаються |
| Коментарі `<!-- … -->` і текст до першого блоку | Не публікуються |

Усі ключі з поясненнями — у [посібнику для QA](https://github.com/dsprogramming/mobile-team-handbook/blob/main/docs/process/qa-bug-reports.uk.md#7-формат-файлу).

---

## Що скрипт перевіряє до створення

Спершу перевіряється **весь файл**, і лише якщо все гаразд, створюється перша issue: через одну помилку на борді не буде половини багів.
Ось справжній вивід на файлі з навмисними помилками:

```
Nothing was created. Fix these in the file:
  - bad.md:8: required field `Actual` is empty (add `actual:` to the front matter or a `### Actual` section)
  - bad.md:10: `Severity` cannot be `Critical`; choose one of: Blocker, Major, Minor
  - bad.md:24: `colour` is not a field of the `bug` form; fields: build, environment, device, preconditions, steps, …
  - bad.md:27: text outside a `### <field>` section; with a form every text belongs to a field
  - bad.md:38: `Severity` is set twice (front matter line 22 and this section)
```

Далі — перевірки на GitHub:

```
Nothing was created. Fix these first:
  - label `priority: hot` does not exist in <org>/<repo> (issues 1, 2, 3); create it or fix the file
  - `Same title twice` appears twice in the file (lines 24 and 34)
  - `…`: `Area` has no option `Catalog`; options: Auth, Networking, Events, Profile, …
  - `octocat` cannot be assigned in <org>/<repo>: wrong login, or not a collaborator
  - parent issue #99999 does not exist in <org>/<repo>
```

Issue з уже наявною назвою не помилка: її пропущено з позначкою `skip, exists as #3`, тож запуск, що обірвався на половині, просто повторюють.

---

## Як повторити з нуля

Приблизно 10 хвилин, з них 5 — встановлення.
Команди для macOS; на Windows замість `python3` пишіть `py`.

### 1. Інструменти

```bash
brew install gh
```

```bash
gh auth login
```

```bash
gh auth refresh -s project
```

Потрібні лише `python3` (є на macOS разом з Xcode Command Line Tools) і GitHub CLI; скрипти не мають сторонніх залежностей.

### 2. Довідник зі скриптами

```bash
git clone https://github.com/dsprogramming/mobile-team-handbook.git ~/handbook
```

### 3. Репозиторій з формою бага

Створіть репозиторій і покладіть у нього форму з довідника `docs/templates/ISSUE_TEMPLATE/bug.yml` як `.github/ISSUE_TEMPLATE/bug.yml`, як у цьому репозиторії.

```bash
gh repo create <login>/qa-demo --private --clone
```

```bash
mkdir -p qa-demo/.github/ISSUE_TEMPLATE && cp ~/handbook/docs/templates/ISSUE_TEMPLATE/bug.yml qa-demo/.github/ISSUE_TEMPLATE/
```

```bash
cd qa-demo && git add -A && git commit -m "Add the bug form" && git push
```

### 4. Борда

```bash
python3 ~/handbook/tools/board/create_board.py --owner <login> --title "QA demo" --repo qa-demo
```

Скрипт створює борду зі статусами `Backlog → Ready → In Progress → In Review → In TestFlight → Done` і полями Work type, Area, Blocked by, друкує її номер і список кроків, які GitHub дозволяє зробити лише в браузері.
Прив'яжіть борду до репозиторію, щоб вона з'явилася на вкладці Projects:

```bash
gh project link <номер> --owner <login> --repo <login>/qa-demo
```

### 5. Файл з багами

Візьміть [regression-2.3.0.md](bug-files/regression-2.3.0.md) з цього репозиторію або порожній [шаблон](https://github.com/dsprogramming/mobile-team-handbook/blob/main/docs/templates/bug-report.md) з довідника.

### 6. Перевірка: нічого не створюється

```bash
python3 ~/handbook/tools/board/create_issues.py --file regression-2.3.0.md --repo <login>/qa-demo --project <номер> --dry-run
```

```
4 issue(s) from regression-2.3.0.md → <login>/qa-demo, board <login> #<номер>

1. App crashes after tapping "Place order" with a saved card  [create]
   labels: bug
   Status: Backlog
   Work type: Bug
   Area: Catalog
…
3. Promo code field has no hint on the checkout screen  [create]
   …
   attach by hand: screens/promo-field.png
…
Dry run: 4 to create, 0 to skip, nothing created.
```

`--show-body --only 1` покаже текст першої issue саме таким, яким його буде опубліковано.

### 7. Створення

```bash
python3 ~/handbook/tools/board/create_issues.py --file regression-2.3.0.md --repo <login>/qa-demo --project <номер> --report created.md
```

Скрипт друкує таблицю з посиланнями на нові issues і список файлів, які треба вкласти вручну; `--report` зберігає її у файл.

### 8. Повторний запуск

Запустіть ту саму команду ще раз: усі чотири баги буде пропущено, нових issues не з'явиться.

### 9. Фіча і sub-issue

```bash
python3 ~/handbook/tools/board/create_issues.py --file feature.md --repo <login>/qa-demo --project <номер>
```

```bash
python3 ~/handbook/tools/board/create_issues.py --file sub-issue-bug.md --repo <login>/qa-demo --project <номер>
```

У `sub-issue-bug.md` змініть `parent: #5` на номер фічі, яку створила попередня команда.

---

## Що лишається ручним і чому

Чесно про межі автоматизації: усе нижче GitHub не відкриває через API.

| Що | Чому | Як зроблено тут |
|---|---|---|
| **Вкладення файлів** (скриншоти, відео) | У GitHub немає API для завантаження вкладень в issue | Локальний скриншот у [#3](https://github.com/dsprogramming/qa-bug-reports-demo/issues/3) скрипт замінив позначкою і вніс у список «вкласти вручну»; після запуску позначку прибрано, а файл [promo-field.png](bug-files/screens/promo-field.png) перетягнуто на її місце, редагуючи опис issue в браузері |
| **Зовнішні картинки** | Працюють, якщо посилання веде на сам файл і відкривається без входу | Скриншот у [#1](https://github.com/dsprogramming/qa-bug-reports-demo/issues/1) — публічне пряме посилання; посилання «Поділитися» з Google Drive чи Dropbox скрипт позначає попередженням |
| **Автоматизації борди** (Auto-add, «Pull request merged → In TestFlight») | Workflows борди налаштовуються лише в браузері | Скрипт ставить issues на борду сам через `--project`, тож без Auto-add вони теж там |
| **Priority і Effort** | Їх ставить тімлід під час розбору; QA ставить лише серйозність | Не заповнюються навмисно |

---

## Структура репозиторію

```
qa-bug-reports-demo/
├── README.md                         ← цей опис
├── .github/ISSUE_TEMPLATE/bug.yml    ← форма бага з довідника: браузер і скрипт читають її однаково
└── bug-files/
    ├── regression-2.3.0.md           ← 4 баги одного регресу → #1–#4
    ├── feature.md                    ← фіча без форми → #5
    ├── sub-issue-bug.md              ← баг-підзадача фічі → #6
    ├── report.md                     ← вивід скрипта для трьох запусків
    └── screens/promo-field.png       ← скриншот, вкладений у #3 вручну
```

---

## Посилання

Усе, з чого зроблено цей репозиторій, лежить у [Mobile Team Handbook](https://github.com/dsprogramming/mobile-team-handbook):

| Що | Де |
|---|---|
| Посібник для QA: поля баг-репорту, назви, серйозність, скриншоти, формат файлу, помилки, чекліст | [docs/process/qa-bug-reports.uk.md](https://github.com/dsprogramming/mobile-team-handbook/blob/main/docs/process/qa-bug-reports.uk.md) |
| Скрипт, який заводить issues з файлу | [tools/board/create_issues.py](https://github.com/dsprogramming/mobile-team-handbook/blob/main/tools/board/create_issues.py) |
| Скрипт, який створює борду | [tools/board/create_board.py](https://github.com/dsprogramming/mobile-team-handbook/blob/main/tools/board/create_board.py) |
| Опис усіх скриптів для борди | [tools/board/README.uk.md](https://github.com/dsprogramming/mobile-team-handbook/blob/main/tools/board/README.uk.md) |
| Форма бага | [docs/templates/ISSUE_TEMPLATE/bug.yml](https://github.com/dsprogramming/mobile-team-handbook/blob/main/docs/templates/ISSUE_TEMPLATE/bug.yml) |
| Порожній шаблон файлу для QA | [docs/templates/bug-report.md](https://github.com/dsprogramming/mobile-team-handbook/blob/main/docs/templates/bug-report.md) |
| Процес борди й інструкція для QA | [docs/process/board-and-workflow.uk.md](https://github.com/dsprogramming/mobile-team-handbook/blob/main/docs/process/board-and-workflow.uk.md) |
