# Fallout 3 Mod Translator

Скрипт `eet_tool.py` и скилл `SKILL.md`, чтобы переводить моды на Fallout 3 на русский по канону 1С. Работает с XML из ESP-ESM Translator (EET4). Нужен только Python 3.10+ и ничего больше.

Репозиторий только для Fallout 3. Для New Vegas и Fallout 4 есть отдельные репозитории.

## Что лежит в репозитории

- `eet_tool.py` - инструмент на стандартной библиотеке Python.
- `SKILL.md` - правила перевода и порядок работы агента.
- `data/.gitkeep` - заглушка. Готовой базы BDD для Fallout 3 здесь пока нет.

`data/bdd.sqlite` и `data/tm.sqlite` не коммитятся.

## База BDD: куда положить

Готового файла BDD в репозитории нет, и выдумывать его нельзя. Возьми базу перевода Fallout 3 (English-Russian) в формате `.eet` от ESP-ESM Translator или уже выгруженный `.xml`/`.xml.gz` и положи в `data/`. Потом собери индекс:

```powershell
cd D:\Projects\follaut3-mod-translator

# если у тебя бинарный .eet
python eet_tool.py index-bdd --bdd "data\BDD_Fallout3_EN-RU.eet" --dump-xml "data\BDD_Fallout3_EN-RU.xml.gz"

# если уже есть XML или XML.GZ
python eet_tool.py index-bdd --bdd "data\BDD_Fallout3_EN-RU.xml.gz"
```

После этого `lookup` и автоподстановка в `prepare` начнут работать. Без базы инструмент тоже запускается, но `lookup` честно скажет, что `bdd.sqlite` нет.

## Как работает

1. **Подготовка.** `prepare` чистит XML, подставляет известные строки из BDD и `tm.sqlite` (если база есть), убирает дубли книг и одинаковых реплик, режет мод на компактные куски и складывает проблемные `STATUS=80/98` в `status_issues.json`.
2. **Короткие глоссарии.** `slice-all` выдает каждому куску только те термины, которые в нем реально встречаются.
3. **Проверка и запись.** `audit` ищет пропуски, запрещенные символы, ошибки `cp1251`, пробелы перед `!`/`?`, расхождения HTML-тегов и форматов, «вы» в диалогах и род игрока. `apply` пишет перевод, сохраняет BOM и CRLF и ставит `STATUS=50` («На проверке»).

## Символы

Без проверенной BDD используется безопасный набор `cp1251`:

- запрещены `ё`, `Ё`, `«`, `»`, `—`, `–`, `…`, фигурные кавычки;
- пиши `е`, `Е`, `"`, `-`, `...`.

Если позже появится BDD, набор можно уточнить по фактическим данным.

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
python eet_tool.py audit "D:\Projects\ESP\MyMod.xml" --work "work\MyMod"
python eet_tool.py apply "D:\Projects\ESP\MyMod.xml" --work "work\MyMod"
```

## BDD: форматы

`index-bdd` понимает `.xml`, `.xml.gz` и бинарный `.eet` (EET4). Для `.eet` можно сразу сохранить нормализованную XML-базу через `--dump-xml`.

## Лицензия

[Apache 2.0](LICENSE)
