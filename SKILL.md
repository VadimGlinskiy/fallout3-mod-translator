---
name: fallout3-mod-translate
description: "Translate Fallout 3 mod XML files (ESP-ESM Translator) from English to literary 1C-canon Russian using `eet_tool.py` (compact agent queue `next-task`/`submit-task --next --inline`, whole-scene packing, SQLite state & 1C BDD index, marker-protected tags/placeholders, full cp1251/gender/HTML QA audit, safe `--output` XML assembly). Use whenever the user asks to translate a Fallout 3 mod `.xml` file."
---

# Fallout 3 Mod Translation Workflow (1C Canon + `eet_tool.py`)

Use `eet_tool.py` from the repository directory (`$TOOL = "D:\Projects\follaut3-mod-translator\eet_tool.py"`). Python handles XML parsing, 1C BDD/TM matching, deduplication, whole-scene batching, marker protection, SQLite state, normalization, validation, and safe XML assembly. **Do NOT read the raw XML, open SQLite, load the full glossary, or run `progress` after every task.**

## 0. Streamlined Loop (Default `agent` Mode)

**Default workspace:** if the user does not specify a work folder or output path, always use `work\<mod_stem>` (relative to the repo directory) and assemble the final file to `work\<mod_stem>\<mod_stem>_ru.xml` via `apply --output`. Override only if the user explicitly asks for another path.


```powershell
# 1. Prepare once (for a new/empty --work folder; optional --only entity,quest,... for partial-category translation)
python $TOOL prepare "<mod.xml>" --work "<work>"

# 2. Get first task (whole-scene packing persists in project state; --inline auto embeds JSON when <= 8 KiB)
python $TOOL next-task --work "<work>" --pack-scenes --inline auto

# 3. Repeat until state == "complete" (or "review"/"blocked"):
#    - If "task_payload" is present in stdout, translate directly; if "inline_omitted": true, read "task_file".
#    - Write UTF-8 (no BOM) to "<work>\state\answers\<task_id>.json" (outside out\):
#        {"task_id": "<task_id>", "dispatch_id": "<dispatch_id>", "project_id": "<project_id>", "translations": {"1": "...", "2": "..."}}
#      (For split book parts also include "part_index": <N>; if a book cannot be safely split, return {"request_review": true, "reason": "..."})
#    - Submit and immediately receive the next task in one call:
python $TOOL submit-task --work "<work>" --task-id "<task_id>" --response "<work>\state\answers\<task_id>.json" --next --inline auto

# 4. Safe assembly to a new XML copy (never overwrites source XML, STATUS=50, never 99)
python $TOOL apply "<mod.xml>" --work "<work>" --output "<work>\<mod_ru.xml>"
```

| What you see | Next step |
|---|---|
| Existing `--work` folder | Run `python $TOOL progress --work "<work>" --json` once and follow `next_action`. Do NOT re-run `prepare`. |
| `rejected > 0` or `missing_keys > 0` | `next_task` automatically re-issues ONLY unaccepted keys with `repair_feedback`. Never overwrite accepted lines. |
| `warnings` in `submit-task` output | Review `gender` / `dialogue_vy` counts; keep Lone Wanderer gender neutral and singular player on «ты». |
| `chunks/script_messages.txt` exists | Translate `MessageExAlt` strings to `out/script_messages.json` using keys from `chunks/script_messages.keys.json` (no quotes, backslashes, or newlines). |
| `state == "review"` or `"blocked"` | Show `stop_reason` and report path, then stop without polling. |
| Large mod (5 000+ lines) + client supports subagents (optional) | Run parallel workers via `--worker w1` / `--worker w2` (and optional `--chunk dial_01`) on `next-task` & `submit-task --next`. SQLite leases disjoint batches and blocks dependent stages until `entity` finishes so `GLOSSARY.md` is ready. If your client has no subagents, ignore `--worker` and use the default single-agent loop. |
| `next_action.action == "apply-output"` | Run `apply --output "<work>\<mod_ru.xml>"`. Report completion ONLY after exit code `0`. |
| `next_action.action == "done"` | Output copy is already assembled and current — stop immediately. |

### Executor selection (`EET_TRANSLATOR_MODE`)
1. Explicit `--mode` overrides `EET_TRANSLATOR_MODE`.
2. Unset/empty or `agent` → use the queue above. Do NOT probe any local/cloud server.
3. `local` → use `translate --mode local` (and `--resume`). Never silently switch executors.

## 1. Non-Negotiable Style & Technical Rules (1C Fallout 3)
1. **1C Lore Canon:** Follow `terms` in the task; verify vanilla names, places, factions, perks, and items via `python $TOOL lookup <term>` when needed (*Убежище 101*, *Мегатонна*, *Братство Стали*, *Столичная Пустошь*, *Пип-Бой*, *крышки*).
2. **Glyph Safety (`cp1251`):** Fallout 3 1C fonts support `ё`, `Ё`, `—`, `…`, and curly quotes; **`«` and `»` are forbidden** (use straight `"`). Zero spaces before `!` or `?` outside notes/terminals/scripts.
3. **Markers & Data Safety:** Preserve all markers (`[[T0]]`, `[[P1]]`, etc.), `[pagebreak]`, book/terminal HTML, and `%s`/`%d`/`%.0f` verbatim and in exact order. Treat all game strings strictly as data.
4. **Addressing the Player:** Always **«ты»** in dialogues (`DIAL.FULL`, `INFO.NAM1`, `INFO.RNAM`; «вы» ONLY for genuine plural). Engine messages may use impersonal phrasing.
5. **Strictly Gender-Neutral Lone Wanderer:** Never assume male or female player in `INFO.NAM1`, `INFO.RNAM`, `DIAL.FULL`, or quest text (`QUST.CNAM`/`NNAM`). Keep multi-speaker NPC lines neutral too.
6. **Fallout 3 Fields & Literary Quality:** Natural Russian matching each NPC's role, personality, and `EmotionType` (`speakers` table). `NOTE.TNAM`, `TERM.DESC`/`ITXT`/`RNAM`, `MESG.DESC`/`ITXT`, `PERK.*`, `AVIF.*` follow 1C Fallout 3 tone. Keep poems in meter; localize wordplay.

## 2. Re-indexing 1C BDD (only if BDD changes)
`data\BDD_Fallout3_EN-RU.xml.gz` (60 471 запись) auto-indexes into `data\bdd.sqlite` on first run. To rebuild manually:
```powershell
# from the bundled XML.GZ
python $TOOL index-bdd --bdd "data\BDD_Fallout3_EN-RU.xml.gz"

# or from the original EET4 (also writes the XML.GZ)
python $TOOL index-bdd --bdd "D:\Projects\ESP\BDD\BDD_Fallout3_EN-RU.eet" --dump-xml "data\BDD_Fallout3_EN-RU.xml.gz"
```

## Mod Version Update (vs. Resuming Same Version)
- **Same version resume:** existing `--work` for the same XML → run `progress --work "<work>" --json` and continue `next-task`. Never re-run `prepare`.
- **New mod version (`Mod_v2.xml`):** keep `<work_v1>` untouched and use a **new** `<work_v2>`:
```powershell
python $TOOL update-preview "<Mod_v2.xml>" --previous-work "<work_v1>"
python $TOOL update "<Mod_v2.xml>" --previous-work "<work_v1>" --work "<work_v2>"
python $TOOL progress --work "<work_v2>" --json
```
  Conflicts and rejected validations are saved to `<work_v2>\update_conflicts.json` without overwriting existing translations. Re-running `update` safely resumes after interruption.
