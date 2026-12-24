---
name: fallout3-mod-translate
description: "Translate Fallout 3 mod XML files (ESP-ESM Translator) from English to literary 1C-canon Russian with the token-efficient `eet_tool.py` toolkit (SQLite BDD index when available, compact chunks, micro-glossaries, cp1251/gender/HTML QA, byte-preserving XML write). Use whenever the user asks to translate a Fallout 3 mod `.xml` file."
---

# Fallout 3 Mod Translation (1C Canon + `eet_tool.py`)

Use `$REPO\eet_tool.py` for ALL mechanical steps: XML validation, BDD matching, deduplication, compact chunking, micro-glossary slicing, QA auditing and byte-preserving XML writing. Spend LLM tokens ONLY on literary translation.

## 1. Non-Negotiable Style & Technical Rules

1. **1C Lore Canon:** verify vanilla names, places, factions, perks and items against `data\bdd.sqlite` via `eet_tool.py lookup <term>`. The bundled BDD has 60 471 запись. Real examples: `Vault 101 -> Убежище 101`, `Megaton -> Мегатонна`, `Brotherhood of Steel -> Братство Стали`. Batch queries in one call.
2. **Glyph Safety (`cp1251`):** the Fallout 3 BDD really contains `ё`, `—`, `…` and curly quotes. `«` and `»` do not occur and are forbidden. Paired glyphs are enabled as a family. Zero spaces before `!` or `?`.
3. **Addressing the Player:** always **«ты»** in `DIAL.FULL`, `INFO.NAM1` and `INFO.RNAM`; «вы» only for genuine plural. Engine messages may use impersonal phrasing.
4. **Strictly Gender-Neutral Lone Wanderer:** the player can be any sex. Never write masculine or feminine past-tense verbs or short adjectives about the player in `INFO.NAM1`, `INFO.RNAM`, `DIAL.FULL` or quest text. Shared multi-sex NPC lines stay neutral too.
5. **Literary Quality:** match each NPC's role, personality and `EmotionType`. Keep poems in meter, localize wordplay, and preserve every book HTML tag and `%s`/`%d` specifier 1-to-1.
6. **Fallout 3 Fields:** `INFO.NAM1`/`INFO.RNAM` = dialogue, `DIAL.FULL` = topic, `QUST.NNAM`/`CNAM` = quest text, `NOTE.TNAM`, `TERM.DESC`/`ITXT`/`RNAM`, `MESG.DESC`/`ITXT`, `PERK.*`, `AVIF.*`. Groups and fields come from `DEFGRUPS.txt`.

## 2. Tag & Format Safety

- Preserve `[pagebreak]`, book HTML (`<p>`, `<br>`, `<font>`, `<i>`, `<b>`, `<DIV>`) and `%s`/`%d`/`%.0f` exactly 1-to-1.
- `audit` reports losses as `tag_err`; `apply` refuses to write while `tag_err` exists.

## 3. Standard Pipeline

```powershell
# Use the folder next to this SKILL.md if cloned into the skills dir, otherwise your clone path:
$REPO = "D:\Projects\follaut3-mod-translator"
$TOOL = "$REPO\eet_tool.py"
```

### Step A - Prepare & Validate
```powershell
python $TOOL prepare "<path_to_mod.xml>" --work "$REPO\work\<ModName>"
```
- If XML is truncated or malformed, stop and ask the user to re-export from ESP-ESM Translator.
- **Resuming:** progress persists in `work\<ModName>\out\*.json`. If `prepare` marks chunks `[DONE]`, skip them and translate only `[TODO]` chunks.
- Check `work\<ModName>\status_issues.json` (all `STATUS=80` plus broken `98/99`). Save reviewed fixes to `out\status_fixes.json`. Never auto-promote `98` to `99`.

### Step B - Translate Entities First, Lock Glossary
- Translate `chunks/ent_*.txt` -> `out/ent_*.json` as `{ "<idx>": "<Russian>" }`.
- Then:
```powershell
python $TOOL build-glossary --work "$REPO\work\<ModName>"
```

### Step C - Translate Scripts, Quests, Books and Dialogues
```powershell
python $TOOL slice-all --work "$REPO\work\<ModName>"
```
- Translate `quests.txt` -> `out/quests.json`, `books_*.json`, `dial_*.txt`. For quests and dialogues write a short `PLOT_SUMMARY.md`.
- If `chunks/script_messages.txt` exists, translate its message text to `out/script_messages.json` using the keys in `chunks/script_messages.keys.json`. Keep command prefixes, script code, and placeholders out of the translation. `apply` inserts only the translated text into `MessageExAlt` and blocks missing or unsafe messages.
- Small/medium mods (`<= ~1,000` entries): translate chunks directly in one session. Large mods (`> ~1,000` entries): use isolated contexts/subagents (verify `out/<chunk>.json` exists on disk after each!) to keep `Cache read` down. Keep player gender neutral on the **first pass**. For each chunk use only its `_glossary.md`, `PLOT_SUMMARY.md` when relevant, the chunk itself, optional `_1c_refs.json`, and Section 1 rules.
- Output `{ "<idx>": "<Russian>" }` to `out/<name>.json`. For dialogues translate ONLY non-`[CTX]` lines from `chunks/<name>.keys.json`.
- Keep each chunk lean: **1 read -> 1 JSON write -> 1 check**.

### Step D - Audit & Write
```powershell
python $TOOL apply "<path_to_mod.xml>" --work "$REPO\work\<ModName>"
```
- `apply` audits, backs up, writes byte-preservingly (BOM, CRLF, untouched tags) and sets `<STATUS>50</STATUS>` («На проверке», NEVER `99`). It re-parses the written XML before replacing the file.
- Fix every blocker: `missing`, `glyph_err`, `cp1251`, `space_err`, `tag_err`, `unreviewed_80`. `vy_err` and `ya_err` are heuristic warnings — do NOT spawn separate fix-workers for them; spot-fix only real issues in one pass.

## 4. Session Discipline
- Chain `build-glossary; slice-all` in one command.
- Do not re-read finished `out/*.json`.
- Call `apply` directly instead of a separate `audit` first.

## 5. BDD for Fallout 3

`data\BDD_Fallout3_EN-RU.xml.gz` is bundled: 60 471 запись, 4,3 МБ, 37 `GRUP` and 53 `GRUP.CHAMP` pairs. It auto-indexes into `data\bdd.sqlite` on first run. Rebuild it from the bundled XML.GZ or from the source EET4:

```powershell
# from the bundled XML.GZ
python $TOOL index-bdd --bdd "data\BDD_Fallout3_EN-RU.xml.gz"

# or from the original EET4 (also writes the XML.GZ)
python $TOOL index-bdd --bdd "D:\Projects\ESP\BDD\BDD_Fallout3_EN-RU.eet" --dump-xml "data\BDD_Fallout3_EN-RU.xml.gz"
```

`data\bdd.sqlite` and `data\tm.sqlite` are gitignored.
