# Fallout 3 Mod Translator

![Format](https://img.shields.io/badge/format-EET4%20XML-2f81f7?style=flat)
![Python](https://img.shields.io/badge/python-3.10%2B-3776ab?style=flat&logo=python&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-none-2ea043?style=flat)
![Canon](https://img.shields.io/badge/canon-1C%20(cp1251)-d29922?style=flat)
![License](https://img.shields.io/badge/license-Apache%202.0-lightgrey?style=flat)

Скрипт (`eet_tool.py`) и скилл для нейросетей (`SKILL.md`) для перевода модов **Fallout 3** на русский по канону 1С. Работает с XML из ESP-ESM Translator (EET4), требует только Python 3.10+ без сторонних библиотек.

> [!TIP]
> **Выборочный перевод (`--only`).** Мод можно переводить не целиком, а по отдельным категориям (указываются в `prepare` через запятую, например `--only entity,quest`):
> - `entity` — названия предметов, оружия, брони, перков, локаций, фракций и имена NPC;
> - `script` — скриптовые сообщения (включая `MessageExAlt`) и всплывающие окна;
> - `quest` — записи и стадии квестов;
> - `book` — тексты записок и терминалов;
> - `dialogue` — темы и реплики диалогов.

## Зачем это нужно

Если просто отдать нейросети XML мода, она тратит лишние токены и ломает файл:
- заново перечитывает базу 1С на мегабайты и тащит весь глоссарий в каждом запросе;
- переводит одинаковые записки, терминалы и реплики по нескольку раз;
- ставит `«»`, которых нет в шрифтах 1С Fallout 3, или ломает плейсхолдеры;
- пропускает текст в `MessageExAlt` или строки со `STATUS=80`.

`eet_tool.py` берёт всю механику на себя — нейросеть занимается только переводом.

## Как это работает

1. **Выгрузка.** Открываешь `.esp`/`.esm` в ESP-ESM Translator и экспортируешь в `.xml`.
2. **Подготовка (`prepare`).** Скрипт сохраняет бэкап, отсекает код и мусор, сам подставляет ванильные строки из базы 1С (и прошлых переводов из `tm.sqlite`), убирает дубли и режет остаток на пачки.
3. **Словарь мода.** Сначала переводятся имена, места и предметы — из них собирается единый глоссарий, чтобы названия не прыгали по всему моду.
4. **Перевод с полным контекстом.** Скрипт выдаёт компактные пачки с короткими вырезками словаря, упаковывает мелкие диалоги целыми сценами (`--pack-scenes`), передаёт агенту **кто говорит (имя, пол, раса), тему, квест, прошлые реплики сцены и подсказку из `SCTX`-скрипта**, после журнала квестов собирает **пересказ сюжета (`PLOT_SUMMARY.md`)**, а для похожих ванильных записок находит **эталон из базы 1С (`1c_refs`)**. Теги и `%s`/`%d`/`%.0f` прячутся за маркеры, следующая задача выдаётся сразу при сдаче текущей (`submit-task --next --inline auto`), а запрещённые `«»` и пробелы перед `!`/`?` вне тегов чинятся автоматически (`ё`, `—`, `…` сохраняются). Текст `MessageExAlt` выносится отдельно в `script_messages.txt`. Если сессия оборвётся — работа продолжится с того же места.
5. **Проверка (`audit`).** Проверяет маркеры, теги, `cp1251`, битую кодировку (`??????`), запрещённые `«»`, статус `80`, лишнее «вы» и пол игрока.
6. **Безопасная сборка (`apply`).** Перепроверяет XML, `FORMID`, BOM и CRLF и пишет результат со статусом `50` («На проверке», никогда не `99`). С `--output` исходник вообще не трогается.

**Что создаётся на диске:** под каждый мод заводится своя рабочая папка `work\<ИмяМода>\` — внутри лежат `orig_backup.xml` (резервная копия), `state\` (очередь SQLite и файлы ответов), `out\` (готовые пачки), `GLOSSARY.md` и `PLOT_SUMMARY.md`. Итоговый переведённый файл сохраняется туда, куда укажешь в `--output` (например, `MyMod_ru.xml` рядом с исходником).

## Быстрый старт

### 1. Скачать

```powershell
git clone https://github.com/VadimGlinskiy/fallout3-mod-translator.git D:\Projects\follaut3-mod-translator
```

База 1С (`data/BDD_Fallout3_EN-RU.xml.gz`, 60 471 запись) уже лежит в репозитории и сама проиндексируется при первом запуске. Если нужна другая база (`.xml`, `.xml.gz` или `.eet`):

```powershell
python D:\Projects\follaut3-mod-translator\eet_tool.py index-bdd --bdd "ПУТЬ_К_BDD.eet" --dump-xml "data\BDD_Fallout3_EN-RU.xml.gz"
```

### 2. Подключить скилл

Скопируй [SKILL.md](SKILL.md) в папку скиллов твоего агента (OpenCode, Claude Code, Antigravity и т. п.):

```text
C:\Users\ТВОЕ_ИМЯ\.agents\skills\fallout3-mod-translate\SKILL.md
```

Если репозиторий лежит в другой папке, поправь путь внутри `SKILL.md`.

### 3. Перевести мод

**Вариант А — через агента (по умолчанию).** Напиши агенту:

```text
Переведи мод для Fallout 3 по скиллу fallout3-mod-translate:
Файл: D:\Projects\ESP\MyMod.xml
Описание мода: [описание с Nexus или путь к README]
```

**Вариант Б — через локальную модель (LM Studio / `llama-server`).** Запусти сервер на `http://127.0.0.1:1234/v1` и выполни:

```powershell
python eet_tool.py translate "D:\Projects\ESP\MyMod.xml" --work "work\MyMod" --mode local --config "config.example.json" --output "D:\Projects\ESP\MyMod_ru.xml"
```

Скрипт подстраивает размер пачек под контекст модели (работает от **4096 токенов**), сам дробит длинные записки и терминалы и умеет продолжать после обрыва (`--resume`).

Готовый `.xml` импортируй обратно в ESP-ESM Translator — все переведённые строки будут со статусом `50` («На проверке»).

## Основные команды

```powershell
# Подготовить мод целиком (бэкап, автоподстановка 1С, дедупликация, нарезка)
python eet_tool.py prepare "D:\Projects\ESP\MyMod.xml" --work "work\MyMod"

# Подготовить только выбранные категории (entity, script, quest, book, dialogue)
python eet_tool.py prepare "D:\Projects\ESP\MyMod.xml" --work "work\MyMod" --only entity
python eet_tool.py prepare "D:\Projects\ESP\MyMod.xml" --work "work\MyMod" --only entity,quest

# Найти термин в базе 1С
python eet_tool.py lookup "Vault 101" "Brotherhood of Steel" "Megaton"

# Проверить перевод и сохранить отчёт аудита
python eet_tool.py audit "D:\Projects\ESP\MyMod.xml" --work "work\MyMod" --report "work\MyMod\audit_report.json"

# Собрать перевод в новый XML (исходник не меняется)
python eet_tool.py apply "D:\Projects\ESP\MyMod.xml" --work "work\MyMod" --output "D:\Projects\ESP\MyMod_ru.xml"
```

<details>
<summary>Дополнительные команды, режимы, переменные среды и коды выхода</summary>

```powershell
# Оценить объём и прогноз токенов до запуска (без сети и создания work)
python eet_tool.py estimate "D:\Projects\ESP\MyMod.xml" --config config.example.json --report "estimate.json"

# Продолжить локальный перевод после обрыва
python eet_tool.py translate "D:\Projects\ESP\MyMod.xml" --work "work\MyMod" --mode local --config config.example.json --resume --output "D:\Projects\ESP\MyMod_ru.xml"

# Очередь задач для агента (упаковка целых сцен + выдача следующей пачки при сдаче)
python eet_tool.py next-task --work "work\MyMod" --pack-scenes --inline auto
python eet_tool.py submit-task --work "work\MyMod" --task-id "<ID>" --response "work\MyMod\state\answers\<ID>.json" --next --inline auto

# Прогресс, остаток и расходы
python eet_tool.py progress --work "work\MyMod"
python eet_tool.py progress --work "work\MyMod" --json
python eet_tool.py progress --work "work\MyMod" --chunk dial_01

# Ручная вычитка спорных строк
python eet_tool.py export-review --work "work\MyMod" --output "work\MyMod\reports\review_edit.jsonl"
python eet_tool.py import-review --work "work\MyMod" --input "work\MyMod\reports\review_edit.jsonl" --author "editor"

# Глоссарий, память переводов и точечная правка "вы/ты"
python eet_tool.py build-glossary --work "work\MyMod"
python eet_tool.py slice-all --work "work\MyMod"
python eet_tool.py slice-glossary --work "work\MyMod" --chunk dial_01
python eet_tool.py tm-import "D:\Projects\ESP\FinishedMod.xml"
python eet_tool.py extract-pronouns --work "work\MyMod" --mode vy

# Записать перевод прямо поверх исходного XML (старый вариант)
python eet_tool.py apply "D:\Projects\ESP\MyMod.xml" --work "work\MyMod"
```

- **Облако и лимит бюджета:** `translate` поддерживает `--mode cloud` и `--mode hybrid` (записки/терминалы в облако, остальное локально), если в [config.example.json](config.example.json) включён `allow_cloud: true`, ключ задан в переменной окружения, указаны тарифы и передан `--max-cost-usd`. Перед каждым запросом резервируется его верхняя цена.
- **Режим через переменную среды:**
  ```powershell
  $env:EET_TRANSLATOR_MODE = "local"     # переводить через LM Studio
  Remove-Item Env:EET_TRANSLATOR_MODE    # вернуть режим агента (по умолчанию)
  ```
  Явный `--mode` всегда главнее переменной.
- **Коды выхода:** `0` — готово; `2` — ошибка аргументов/конфига; `3` — перевод не завершён или есть строки на вычитку; `4` — сервер недоступен; `5` — упёрлись в бюджет; `6` — папка `work` от другого файла или занята.
- **Откат и автотесты:** с `--output` исходник и `orig_backup.xml` не меняются (достаточно удалить новый файл). Тесты без GPU и сети: `python -m unittest discover -s tests -v`.

</details>

## Замеры на реальном моде

A/B-тест в двух пустых сессиях на **`ArsenalEnhancedSuite_97808517.xml`** (10 151 запись, модель `opencode/subq-savant-1.4-free`, данные из `opencode.db`):

| Показатель | Без скилла (A, 28 воркеров) | Со скиллом (B, 11 воркеров) | Разница |
|---|---:|---:|---:|
| Вызовы (оркестратор + воркеры) | 261 | **187** | **-28,4%** |
| Output | 302 245 | **251 775** | **-16,7%** |
| Reasoning | 968 203 | **755 787** | **-21,9%** |
| Output + Reasoning | 1 270 448 | **1 007 562** | **-20,7%** |
| Токены воркеров | 14 091 348 | **9 357 673** | **-33,6%** |
| Всего токенов (с оркестратором)* | 22 125 462 | 25 781 261 | +16,5% |
| Время* | 43,5 мин | 51,1 мин | +17,5% |
| Закрыто `STATUS=80` | 0 (осталось 31) | **31** (`unreviewed_80 = 0`) | — |

*\*11 воркеров B потратили на **33,6% меньше** токенов, чем 28 воркеров A. Небольшой плюс в итоге дали накладные расходы главной сессии-оркестратора плюс закрытие 31 строки `STATUS=80` и 47 правок после `audit`.*

- **Экономия `prepare`:** `Auto-1C` — 217 записей, дубли — 165. Сумма `11` срезов `*_glossary.md` — `75 708` Б против `715 044` Б полного глоссария (**-89,4%**).
- **Результат:** `apply` прошёл чисто без `--force`, 9 463 строки в `STATUS=50`, старые `STATUS=98/52/1` нетронуты, `0` ошибок `audit`.

## Правила перевода

- Ваниль строго по канону 1С из `bdd.sqlite` («Столичная Пустошь», «Убежище 101», «Братство Стали», «Мегатонна», «Пип-Бой», «крышки»).
- Вместо `«` и `»` используются прямые кавычки `"` (`ё`, `—`, `…` в шрифтах Fallout 3 есть, проверка `cp1251`).
- Подстановки (`%s`, `%d`, `%.0f`) и разметка записок/терминалов сохраняются 1-в-1.
- В диалогах к игроку на «ты» («вы» — только ко множеству людей).
- Про игрока — без мужского и женского рода, нейтрально.

## Другие игры и проверка перевода

| Серия | Репозитории |
|---|---|
| **The Elder Scrolls** | [TES III: Morrowind](https://github.com/VadimGlinskiy/morrowind-mod-translator) · [TES IV: Oblivion](https://github.com/VadimGlinskiy/oblivion-mod-translator) · [TES V: Skyrim](https://github.com/VadimGlinskiy/skyrim-mod-translator) |
| **Fallout** | **Fallout 3** · [Fallout: New Vegas](https://github.com/VadimGlinskiy/vegas-mod-translator) · [Fallout 4](https://github.com/VadimGlinskiy/fallout4-mod-translator) |
| **Проверка (QA)** | [Universal Mod Translation QA](https://github.com/VadimGlinskiy/mod-translation-qa) — независимая офлайн-проверка готовых XML (орфография, грамматика, смысл, теги, автопатчи) |

## Лицензия

[Apache 2.0](LICENSE)
