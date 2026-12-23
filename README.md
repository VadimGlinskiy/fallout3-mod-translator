# Fallout 3 Mod Translator

Скрипт `eet_tool.py` и скилл `SKILL.md`, чтобы переводить моды на Fallout 3 на русский по канону 1С. Работает с XML из ESP-ESM Translator (EET4). Нужен только Python 3.10+ и ничего больше.

Репозиторий только для Fallout 3. Для New Vegas и Fallout 4 есть отдельные репозитории.

## Что лежит в репозитории

- `eet_tool.py` - инструмент на стандартной библиотеке Python.
- `SKILL.md` - правила перевода и порядок работы агента.
- `data/BDD_Fallout3_EN-RU.xml.gz` - база перевода Fallout 3: 60 471 запись, 4,3 МБ.

`data/bdd.sqlite` и `data/tm.sqlite` не коммитятся.

## BDD уже в репозитории

`data/BDD_Fallout3_EN-RU.xml.gz` лежит в репозитории. При первом запуске он индексируется в `data/bdd.sqlite`. В базе 37 групп и 53 пары `GRUP.CHAMP`. Пересобрать индекс можно из XML.GZ или из исходного EET4:

```powershell
cd D:\Projects\follaut3-mod-translator

# из готового XML.GZ
python eet_tool.py index-bdd --bdd "data\BDD_Fallout3_EN-RU.xml.gz"

# из бинарного .eet (заодно перезапишет XML.GZ)
python eet_tool.py index-bdd --bdd "D:\Projects\ESP\BDD\BDD_Fallout3_EN-RU.eet" --dump-xml "data\BDD_Fallout3_EN-RU.xml.gz"
```

## Как работает (простыми словами)

1. **Выгрузка из игры.** Ты открываешь мод (`.esp`/`.esm`) в программе ESP-ESM Translator и сохраняешь его в `.xml`.
2. **Подготовка (делает скрипт за пару секунд).** Скрипт делает резервную копию оригинала, выкидывает служебный код и мусор, сам подставляет готовые переводы ванильных имён/предметов/книг из официальной базы (и из прошлых твоих модов через `tm.sqlite`), убирает дубли и делит оставшийся текст на аккуратные пронумерованные пачки.
3. **Словарь мода.** Сначала нейросеть переводит только короткую пачку с именами персонажей, названиями мест и предметов. Из этого скрипт собирает единый словарь мода, чтобы один и тот же персонаж или предмет везде назывался одинаково.
4. **Короткие шпаргалки на каждую пачку.** Для каждого куска текста скрипт вырезает только те термины из словаря и официальной базы, которые реально встречаются в этом куске — нейросеть не перечитывает всю базу заново.
5. **Перевод по кускам (можно прерываться).** Нейросеть переводит журнал квестов, пишет короткий пересказ сюжета, а затем переводит книги и диалоги. Каждый готовый кусок сразу сохраняется отдельным файлом в папке `work` — если сессия оборвётся, следующий запуск с тем же промптом сам пропустит готовое (`[DONE]`) и продолжит с места остановки (`[TODO]`).
6. **Проверка на ошибки.** Перед записью скрипт сам проверяет весь перевод: нет ли пропусков, не потерялись ли теги и плейсхолдеры, нет ли запрещённых символов шрифта, не пролезло ли «вы» вместо «ты» и не перепутан ли пол игрока.
7. **Безопасная сборка обратно.** Если ошибок нет, скрипт аккуратно подставляет все переводы по номерам во временный файл, перепроверяет целостность XML и только потом заменяет `.xml` (не трогая служебные поля, BOM и CRLF). Всем новым строчкам ставится статус `50` («На проверке», не зелёный `99`) — загружаешь `.xml` обратно в ESP-ESM Translator, пробегаешься глазами и собираешь готовый мод.

## Символы

Проверено по `bdd.sqlite`:

- есть в базе и разрешены: `ё`, `Ё`, `—`, `–`, `…`, фигурные кавычки;
- нет в базе и запрещены: `«`, `»`.

Парные глифы включаются парой: если в BDD есть `ё`, разрешена и `Ё`. Если нужен другой набор, правь `FORBIDDEN_GLYPHS` в `eet_tool.py`.

## Группы Fallout 3

Список групп и полей взят из `DEFGRUPS.txt`. В работе учитываются, например, `INFO.NAM1`/`RNAM`, `DIAL.FULL`, `QUST.NNAM`/`CNAM`, `NOTE.TNAM`, `TERM.DESC`/`ITXT`/`RNAM`, `MESG.DESC`/`ITXT`, `PERK`, `AVIF`.

## Как пользоваться

```powershell
cd D:\Projects\follaut3-mod-translator

# подготовить мод
python eet_tool.py prepare "D:\Projects\ESP\MyFallout3Mod.xml" --work "work\MyFallout3Mod"

# после перевода сущностей
python eet_tool.py build-glossary --work "work\MyFallout3Mod"
python eet_tool.py slice-all --work "work\MyFallout3Mod"

# проверить и записать
python eet_tool.py apply "D:\Projects\ESP\MyFallout3Mod.xml" --work "work\MyFallout3Mod"
```

Скилл подключается копированием `SKILL.md` в `C:\Users\<имя>\.agents\skills\fallout3-mod-translate\SKILL.md`. Если репозиторий лежит не в `D:\Projects\follaut3-mod-translator`, поправь путь внутри скилла.

Готовый `.xml` заливается обратно в ESP-ESM Translator. Строки будут со статусом `50`.

## Команды вручную

```powershell
python eet_tool.py lookup "Vault 101" "Brotherhood of Steel"
python eet_tool.py prepare "D:\Projects\ESP\MyMod.xml" --work "work\MyMod"
python eet_tool.py build-glossary --work "work\MyMod"
python eet_tool.py slice-glossary --work "work\MyMod" --chunk dial_01
python eet_tool.py slice-all --work "work\MyMod"
python eet_tool.py tm-import "D:\Projects\ESP\FinishedMod.xml"
python eet_tool.py extract-pronouns --work "work\MyMod" --mode vy  # выгрузить старые диалоги с "вы" (или --mode ty) в chunks\pronouns.txt
python eet_tool.py audit "D:\Projects\ESP\MyMod.xml" --work "work\MyMod"
python eet_tool.py apply "D:\Projects\ESP\MyMod.xml" --work "work\MyMod"
```

## BDD: форматы

`index-bdd` понимает `.xml`, `.xml.gz` и бинарный `.eet` (EET4). Для `.eet` можно сразу сохранить нормализованную XML-базу через `--dump-xml`.

## Тест на реальном моде

A/B-тест в двух отдельных пустых сессиях на **`ArsenalEnhancedSuite_97808517.xml`** (10 151 запись). Одна и та же модель (`opencode/subq-savant-1.4-free`), цифры из `opencode.db`:

| Что мерили | Без скилла (A, 28 воркеров) | Со скиллом и `eet_tool.py` (B, 11 воркеров) | Разница |
|---|---:|---:|---:|
| Вызовы (оркестратор + воркеры) | 261 | **187** | **-28,4%** |
| Output | 302 245 | **251 775** | **-16,7%** |
| Reasoning | 968 203 | **755 787** | **-21,9%** |
| Output + Reasoning | 1 270 448 | **1 007 562** | **-20,7%** |
| Токены воркеров | 14 091 348 | **9 357 673** | **-33,6%** |
| Всего токенов (с оркестратором)* | 22 125 462 | 25 781 261 | +16,5% |
| Время* | 43,5 мин | 51,1 мин | +17,5% |
| Закрыто `STATUS=80` | 0 (осталось 31) | **31** (`unreviewed_80 = 0`) | — |

*\*Сами 11 воркеров B потратили на **33,6% меньше** токенов, чем 28 воркеров A (`9,36M` против `14,09M`), и сгенерировали на **20,7% меньше** текста. Небольшой плюс в итоге и по времени дали накладные расходы главной сессии-оркестратора (`16,42M` токенов за `97` вызовов) плюс закрытие `31` строки `STATUS=80` и `47` правок после `audit`.*

- **Экономия `prepare`:** `Auto-1C` — 217 записей, дубли — 165, `Auto-TM` — 0. Сумма `11` срезов `*_glossary.md` — `75 708` Б (медиана ~5 КБ на воркер) против `715 044` Б полного глоссария (**-89,4%**).
- **Качество и безопасность:** финальный `apply` прошёл чисто без `--force` (`missing 0`, `glyph 0`, `cp1251 0`, `space 0`, `tag 0`, `unreviewed_80 0`), `9 463` строки в `STATUS=50`, старые `STATUS=98/52/1` нетронуты, `STATUS=99` нет, `0` мутаций.

## Другие игры

- [TES III: Morrowind](https://github.com/VadimGlinskiy/morrowind-mod-translator)
- [TES IV: Oblivion](https://github.com/VadimGlinskiy/oblivion-mod-translator)
- [TES V: Skyrim](https://github.com/VadimGlinskiy/skyrim-mod-translator)
- **Fallout 3** (этот репозиторий)
- [Fallout: New Vegas](https://github.com/VadimGlinskiy/vegas-mod-translator)
- [Fallout 4](https://github.com/VadimGlinskiy/fallout4-mod-translator)

## Лицензия

[Apache 2.0](LICENSE)
