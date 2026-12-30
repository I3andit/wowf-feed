# wowf-feed contract: data (v1) and page code (v2, 2026-11-03)

The research feed for Jason's self-hosted WoW Forever Command Table. The WoW Forever Bot (Grok) writes ONE file, `wowf-data.json`, to the public repo `I3andit/wowf-feed` on branch `main`. Jason's EliteDesk pulls it every 15 minutes, checks it, and only then shows it. A file that fails the check is ignored and the page keeps the last good copy, so a bad push never breaks the page, but it also never shows up.

Since v2 the Bot also owns the page itself: its code lives in this repo under `site/`, and the EliteDesk rebuilds the page when `site/` changes (see **Page code** at the end).

Source of truth for this contract: `Fun Builds/WoW Forever/command-table-site/DATA_CONTRACT.md` in Jason's vault. The data checker is `server/validate.py` next to it; the page build gate is `server/site_builder.py`.

## Shape

The same sections and constant names as `research-data.json` from the Nov 3 export, minus `_about` and `inline_page_lists`, plus `page_lists`, optional `captions`, and `_meta`. Every constant keeps the exact structure the page code reads (tuples stay tuples, field names unchanged).

| Section | Keys |
|---|---|
| `schedule` | `LAUNCH_MS`, `RAIDS_MS` (epoch ms), `LAUNCH_ISO`, `RAIDS_ISO` |
| `characters` | `CHARS`, `CHAR_PROFS`, `SKILL_KEYS` |
| `meta_board` | `META` |
| `talents` | `TREES`, `ORDERS`, `STATIC`, `BUILD_DEFS`, `WHY`, `PATH_NODES` |
| `rotations` | `ROT` |
| `naga` | `NAGA`, `KEYS12`, `ROWS12`, `NAGA12`, `SETUP12` |
| `macros` | `WFDB_AFF`, `WFDB_DEMO`, `WFDB_ENH`, `MACROS` |
| `professions` | `TRAIN_STD`, `PROFS`, `SKIN_ZONES`, `LEATHER`, `PIN_TRAIN`, `PROF_PINS`, `PROF_WHY` |
| `gear` | `SHAM_GEAR`, `LOCK_GEAR`, `QUALITY`, `ITEM_INFO`, `GEAR_SHEETS` (`sham`, `lock`, optional `K`), `GEAR_EXTRA_IDS` |
| `dungeons` | `DUNGEONS`, `DUN_NOTES_LOOT`, `DKEYS`, `PRESET_BASE`, `PRESETS`, optional `LOOT`, optional `STAT_WEIGHTS` (below), optional `DUN_NOTES_K` (Kestrik, at the end) |
| `trainers` | `TRAINER_RAW`, `TRAIN_SRC`, `TRAIN_NOTE` |
| `addons` | `INSTALLED` |
| `launch_night` | `LAUNCH_ITEMS`, `ROUTES`, `corvin_first_session` {`FIRST_ROUTE`, `FIRST_SPELL_ICON`, `FIRST_TRAINER`, `FIRST_SRC`} |
| `progress` | `PROGRESS`, `CHECK_IDS`, `DEFAULT_CHECKS` (the page recomputes the last two; keep them accurate or leave them as they are) |
| `tags` | `PRE_LABEL`, `NOTES_PRE`, `PRE_MARKS` |
| `page_lists` | The lists that used to be written inline in the page (below) |
| `captions` | Optional. Section id → caption string, overrides the built-in caption (e.g. replace "Pre-launch only" on `meta` after launch). Ids: ding, first, launch, chars, meta, feed, path, builds, rotations, naga, profs, gear, macros, addons, progress |
| `_meta` | `version` (integer, bump on every push), `generated_at` (ISO date or date-time ET), `source` (short text), `notes_commit` (vault commit the notes were read at, or null), optional `notes` (one short line shown in the page header) |

**Profession trainer ranks (2026-11-17).** Every `professions.PROFS[].train` list keeps exactly three rows in rank order: Journeyman, Expert, Artisan, each `[skill it opens at, text]`. The page picks the row from the cap the game sync reports (75 means Journeyman is still untrained, 150 Expert, 225 Artisan) and shows "Train now" when the skill has reached that row's number. A missing or reordered row would point the hint at the wrong rank. Every list already has this shape, so nothing changes. Without a game sync the page still guesses the rank from the skill number.

**Per-character profession texts (2026-11-17).** A profession's route (`steps`), trainer rows (`train`) and camp items (`perks`) are shared by everyone who has it. Its texts can differ per character through the optional `professions.PROFS[].by_char`, an object keyed by `"C"`, `"V"` or `"K"`. Each entry may hold only these keys, all optional:

| Key | Shape | What it does for that character |
|---|---|---|
| `notes` | `[string]`, not empty | Replaces the shared `notes` list ("Forever changes"). Copy the shared lines you want to keep; they do not follow later edits to the shared list. |
| `notes_extra` | `[string]`, not empty | Added after the notes (the shared ones, or the replacement). Use this when the shared notes are fine and one line is missing. |
| `why` | string | Replaces `PROF_WHY[<key>]` under the slider. |
| `checked` | string | Replaces `checked` in the "Route: ForeverArtisan · ..." line. No full stop at the end, the page adds it. |
| `pins` | `[{at, label, tip}]`, `at` a number from 0 to 300 | Added to the shared `PROF_PINS[<key>]` chips and slider diamonds, sorted by `at`. |

A character with no entry sees the shared texts, so adding `by_char.K` changes nothing for Corvin or Zanjiro. There is no per-character `steps` yet: a craft that only one character wants goes in `notes_extra` and `pins`, not in the shared route. `PROFS[].who` is a label the page does not show; who has a profession is `characters.CHAR_PROFS`. The checker rejects an unknown key or a wrong shape here (rule 6).

### page_lists

| Key | Type | Where it shows |
|---|---|---|
| `meta_raid_watch` | `{lead, tone, text}` callout, tone `warning` or `info` | Meta board |
| `meta_links`, `feed_links`, `addons_links_shaman`, `addons_links_warlock`, `addons_links_both` | `[{title, site, date?, href}]` | Link cards |
| `feed_racials_left`, `feed_racials_right` | `[{label, value}]` | Pinned racials |
| `feed_rows` | `[{lead, title, detail, meta, status: {label, tone}}]`, newest first; label one of Official / Unofficial / Unofficial, single source / Sim, pre-launch; tone `success` for Official, `warning` otherwise | Patch and datamine feed |
| `feed_notes_out_of_date`, `talents_enh_bullets` | `[string]` or `[{text, _source?, _date?}]` | Bullet lists |
| `talents_level60`, `talents_brand`, `naga_when_to_swap` | `{lead, tone, text}` | Callouts |
| `naga_setup6` | `[{title, detail}]` | Steps |
| `profs_note_skinning`, `profs_note_tailoring`, `profs_note_trainers`, `profs_note_slider`, `gear_raid_preview`, `macros_skip`, `addons_installed_note`, `addons_install_note` | `{text}` | Paragraphs |

Items may carry extra `_source` / `_date` fields; the page ignores unknown fields.

### dungeons.LOOT and dungeons.STAT_WEIGHTS (optional, added 2026-11-10)

The page's "Dungeon gear" panel lists what each dungeon gives a character and compares it with the gear the game sync reports as equipped. Both keys are optional; a dungeon with no `LOOT` rows shows the board's own gear picks from it instead.

`LOOT` is a list with one object per item per dungeon:

| Field | Meaning |
|---|---|
| `dkey` | The dungeon's key from `DKEYS` (same index as its `DUNGEONS` row). Required. |
| `item` | Exact item name. Required. |
| `id` | Item id when the source gives it (lets the page spot an item already worn). |
| `q` | Quality number as in `gear.QUALITY` (2 uncommon, 3 rare, 4 epic). |
| `slot` | One of Head, Neck, Shoulder, Back, Chest, Wrist, Hands, Waist, Legs, Feet, Finger, Trinket, Main Hand, One-Hand, Two-Hand, Off Hand, Ranged. Required. |
| `type` | Armor or weapon type (Cloth, Leather, Mail, Staff, Wand, Shield...). |
| `req` | Level required to equip. |
| `boss` or `quest` | Where it comes from: the boss name, or the quest name for a quest reward. |
| `rate` | Drop chance as text. Say "(Classic)" when the number is Classic data and "(Forever)" only when a Forever source publishes it. Leave out when unknown. |
| `stats` | Object using only these keys: `dps` (weapon damage per second; for a wand in the Ranged slot it is scored with the `wand` weight), `str`, `agi`, `sta`, `int`, `spi`, `sp` (spell power or spell damage, all schools), `shadow`, `fire`, `frost`, `nature` (spell damage for that one school only, added 2026-11-10), `heal`, `ap`, `crit`, `hit` (both in percent: 1 means 1%), `mp5`, `hp5`, `armor`, and since 2026-12-30 `speed` and `proc` (see "Weapon speed and effects" below). Leave out zero stats. Leave the whole object out when no source publishes the item's stats. |
| `for` | Who it is for: a list of `"C"` Corvin, `"V"` the shaman, `"K"` Kestrik. Left out means Corvin and the shaman only; Kestrik sees a row only when `"K"` is listed. |
| `note` | Short caveat: procs, on-use effects, Classic-only numbers. |
| `_source`, `_date` | Source URLs (separated by " ; ") and the date read. |

`STAT_WEIGHTS` is `{ "V": { stat: points per 1 of that stat }, "C": { ... }, "K": { ... } }` and replaces the page's default stat priorities, one character at a time (a character you leave out keeps the defaults). A full set replaces the defaults for that character, so include every stat that should count. `wand` is the weight for wand DPS in the Ranged slot. Send it only with a cited Forever source.

The upgrade score on the page is the stat change times these weights. It is an estimate, not a simulation.

**Zanjiro's weights are the addon's (since 2026-12-30). Do not send `STAT_WEIGHTS.V`.** The page's built-in set for him is the War Table addon's own, level steps included: `dps` 14, `str` 2, `ap` 1, `sta` 0.6, `crit` 16, `spi` 0.2, `sp` 0.7, `mp5` 1, `armor` 0.02, `proc` 9; `int` 0.45 to level 9, 1.0 to 19, 1.3 after; `agi` 0.2 to 9, 0.39 to 19, 0.63 to 29, 0.78 to 39, 0.81 after; `hit` 20 to 39, 4 after; `slow` 0 to 39, 1.7 after. A `STAT_WEIGHTS.V` in the feed replaces that whole set on the page and, through the export, in the addon, and both then lose the level steps. If the numbers should change, ask Claude: they are changed in the addon and the page together.

### Weapon speed and effects: `stats.speed` and `stats.proc` (added 2026-12-30)

The addon has scored both since 1.21.0, from the ForeverMyBIS addon's data. The page scores them from these two `stats` keys:

| Key | Meaning |
|---|---|
| `speed` | The weapon's swing speed in seconds, as its tooltip prints it (3.4). Only on rows whose `slot` is Two-Hand, One-Hand or Main Hand. |
| `proc` | What the item's effect adds on average, in damage a second. For a chance-on-hit or equip effect that deals damage: its damage times how often it goes off a minute, over 60 (294 damage once a minute is 4.9). For an effect that gives a stat for a time: the stat's points (its weight above times the amount) times the share of the time it is up, over 9. Any slot. Leave it out for a stun, a slow, a Use effect or anything else with no number; say so in `note`. |

How the page uses them. A weapon scores `slow` weight times its DPS times the seconds its speed is over the reference (3.3 for Two-Hand, 2.4 for One-Hand and Main Hand); a slower weapon scores higher from level 40 on, when he has Stormstrike. `proc` scores at 9 a point. Only a character with those weights is scored on them, which today is Zanjiro alone; for the others the two show in the stat list and count for nothing.

Both are compared only once the game sync sends the worn weapon's own speed (WoWForeverSync 1.2.0, with the War Table addon and ForeverMyBIS installed), so a drop is never scored against a worn weapon whose effect the page cannot see. Speed counts only when the row and the worn weapon both have one. A weapon row without `speed` is still scored on its other stats.

Worn gear arrives from the game in the client's own units. The page turns crit and hit rating into percent (14 and 10 rating to 1%) and reads single-school damage under the client's names as `shadow`, `fire`, `frost` and `nature`, so `stats` in the feed stay in percent and short names.

### The game's own answer: synced `weights`, `build` and `picks` (added 2026-12-30)

Since WoWForeverSync 1.3.0 and War Table 1.24.1 the game sync carries, per character, what the War Table addon itself uses and says. The page shows that and works out no second answer. None of it is in the feed and none of it is yours to send: it comes from the game through `POST /api/sync`, and the page reads it from `GET /api/game`.

| Field on a character's game record | Meaning |
|---|---|
| `weights` | The stat weights the addon is scoring with right now, `{ stat: points }`, same keys as `STAT_WEIGHTS`. Since War Table 1.24.0 the shaman's `hit`, `slow` and `int` follow his talents, not his level. |
| `build` | `{ wt, level, from, by, made, main, points, trees, mismatch }`. `points` is the talent points per tree (`[4, 34, 11]`), `trees` their names, `main` the tree with the most points, `made` the tree the weights were made for, `mismatch` a sentence when those two differ. `by` says what the weights follow: `talents`, `level` or `board`. `wt` is the addon's version and `level` the level all of it was read at. `points`, `trees` and `main` are left out when the game gave no talents. |
| `picks` | The addon's "Go here next": `{ places, more, buy, toward, loading }`. `places` is at most five, best first, each `{ kind, name, short, count, gain, value, certain, party, ranked, items }` with at most three `items` (`{ name, id, score, slot, over, how, need }`). `kind` is `dungeon`, `quests`, `vendor`, `rep`, `craft`, `camp` or `honor`. `gain` is the sum of the upgrades, `value` what the trip is worth (a certain reward in full, a dungeon drop at three in ten). `buy` is gear that gold gets, `toward` gear with a requirement missing. `loading` counts items the game had not loaded when it was read. Left out when the ForeverMyBIS addon is not running. |

How the page uses them.

- **Weights.** `weightsOf` takes a character's synced `weights` first, when they were made at the level the page shows. The feed's `STAT_WEIGHTS` set and the page's built-in set are the fallback: a character not logged in since the addon update, the War Table switched off, or a level moved by hand on the page. Single-school damage (`shadow`, `fire`, `frost`, `nature`) has no weight in the addon, so it keeps the proportion to `sp` that the page's own set gives it.
- **Build.** The character card shows "Talents 4/34/11 · Enhancement · from the game", and the `mismatch` sentence in orange when there is one.
- **Pick.** Dungeon gear opens with "In game, War Table says: Go to X", the items to get there, the places after it, and the buy and work-toward lines. When a dungeon among the places is a row of `dungeons.DUNGEONS` (matched by name, "(new)" ignored), the first such dungeon is the one the section opens on.

What this means for the feed. Keep adding `dungeons.LOOT` rows: they still fill the list under the pick, the tooltips and the gear sheet scores. Do not try to make the feed agree with the pick, and do not write a "best dungeon" of your own for a character whose record has `picks`: the page takes the pick from the game. The addon ranks from the ForeverMyBIS addon's data inside the game, which the feed cannot see, so its list can name an item your rows do not have and can score an item a little differently. That is expected. `STAT_WEIGHTS` is still read for a character whose record has no `weights`.

A record without these fields shows the page exactly as it was before.

### Gear pick extras: `alts` and `stats` (optional, added 2026-11-10)

Each pick in `gear.GEAR_SHEETS` may carry two more optional fields.

- `alts`: a list of alternates, `[{ "item": "Exact Item Name", "label": "Alt — short reason", "how": "how to get it", "stats": { ... } }]`. When present it replaces the single `alt` / `alt_label` / `alt_acquisition` trio for display, so put every alternate in it, the old one included. Leave the old trio in place too if you like; the page ignores it once `alts` exists.
- `stats`: the pick's own stats, same keys as `dungeons.LOOT`. Only needed for picks that have no `LOOT` row (crafted items, world quests, vendor items). Picks and alternates that match a `LOOT` row by exact item name take their stats, slot and item id from that row.

The sheet shows "Score N" on every pick and alternate that has stats, plus the change against the item worn in game when the game sync has that item's stats. Keep any score you write into how-to text in step with these stats, because the page number is computed and yours is typed.

**Hover boxes (page behaviour since 2026-11-21).** Hovering a gear icon on the sheet, in an upgrade path or in Dungeon gear lists the item's stats one per line, from the same place the score reads them: the pick's own `stats`, else the `LOOT` row with the same item name. An item with neither says "No stats on the table for this item yet", so a missing `stats` is now visible to Jason. A `LOOT` row's hover box also shows `req` and the boss or quest. Nothing to add for this; it is one more reason to give every pick stats. The Macros section sits right under Naga binds since the same day (Jason's ask); section ids did not change.

### Respec plans and reference copies (optional, added 2026-11-10)

A class's leveling plan can change talent order part way up. The page reads these optional fields on `talents.BUILD_DEFS` entries:

| Field | Meaning |
|---|---|
| `primary` | `true` on the one warlock build Corvin follows. Its `seq` becomes the default guide for Next ding, Rotations, Naga and the path. A guide pick saved before this build was primary resets to it once. Only one build per class. |
| `respec_at` | The level of the respec. Put it on both halves of the plan. |
| `before` | On the main build: the `key` of the build that is in force below `respec_at`. |
| `then` | On the first-half build: the `key` of the main build. A build with `then` is not offered as a guide of its own. |

What the page does with a respec plan: the talent planner, Next ding and the launch card use the first-half order below `respec_at` and the main order from it on (all points re-spent from the main order's first point). The planner shows a "Respec at N" banner, a marker in the level strip and on the slider. Next ding shows the countdown, and one level before the respec it prints the body of the `PATH_NODES` entry whose `at` equals `respec_at`, so keep the respec instructions in that node. A rotation step or unlock that names a `talent` from the main order never shows a level below `respec_at`.

Reference copies. When Corvin's picked guide is not the primary plan, the page swaps to the kept copies when they exist, so keep them complete:

- `rotations.ROT.aff` and `.demo`: `quest_icy` and `dungeon_icy` (same shape as `quest` / `dungeon`). The Rotations card also has a reference button that shows them on request.
- `naga.NAGA.aff` and `.demo`: `auto_icy` (same shape as `auto`).
- `talents.PATH_NODES_ICY` (same shape as `PATH_NODES`). The old hardcoded path cards (Soul Link respec, respec cost, Spec 2 at 40) only show with these.

On the primary plan the path header is built from the main build (short name plus its final split) and the two cards under the timeline are the two builds' `label`, `blurb`, `src`, `date` and `tag`. A `PATH_NODES` entry's `_tag` shows as a chip under its text.

Names the page derives, so word them with that in mind: the guide picker and the path header call a respec plan "<first word of the main build's label> respec <level>" (for example "Mobalytics respec 26"). Corvin's first Rotations and Naga tab is called "Leveling (<first word of ROT.aff.quest.src[0].label>)" on a primary plan and "Affliction" otherwise. From `respec_at` the Demonology tab is the one opened by default. The hero line under Corvin's name is `characters.CHARS[1].line`.

Section captions were already data: `captions.path`, `captions.builds`, `captions.rotations`, `captions.naga` and `captions.macros` replace the built-in captions (see the `captions` row in the table above).

### Naga keys and the priority strip (page behaviour since 2026-11-10)

- Plate slots map to buttons in order on both plates: slot 1 is Naga 1, slot 6 is Naga 6, then Shift+1 to Shift+6 (6-button plate) or buttons 7 to 12 and then Shift (12-button plate). The old back-column remap (6, 5, 4) is gone. The drawing still shows the physical columns.
- Slot order is: learned rotation entries in the order of the first rotation step they cover, then learned utility entries in pool order, then everything not learned yet.
- The number on a step in the Rotations priority strip is the Naga key that step sits on ("S2" is Shift+Naga 2). It is looked up by step name in `naga.NAGA[spec].auto.pool[].covers`, or the step's own slot when no pool entry covers it.
- A step shows no number when it is not learned yet at the character's level, when it is listed in `auto.skip`, or when no pool entry covers its name. So to give a Dungeon step a number, add its exact step name to the `covers` of the pool entry it is pressed with (for example "Shadow Bolt filler" on the Shadow Bolt entry). Steps with their own button that only exist in the Dungeon list need a pool entry that covers them.
- Two steps covered by one pool entry show the same number, and a locked step that will share a live key says so in its hover text.

## Rules the checker enforces (a push that breaks one is ignored)

1. Valid JSON, under 2 MB, every section and key in the table above present.
2. Tick ids stay unique across launch items, route steps, gear rows, dungeons, progress and gear extras. Since 2026-11-17 the page also builds `dk<DKEYS key>` for Kestrik's dungeon clears, so no other id may start with `dk`. Since 2026-11-21 it also builds `dd<DKEYS key>` for Drazhul's dungeon clears and `D.<pick id>` for his gear ticks, so no other id may start with `dd` or `D.`.
3. **Ids keep their meaning.** Saved progress is stored by tick id:
   - Explicit ids (`la*` in LAUNCH_ITEMS, `p*` in PROGRESS, GEAR_EXTRA_IDS, DKEYS) can be added anywhere but never removed or reused for something else.
   - Numbered rows mean "row n": ROUTES steps, SHAM_GEAR rows and LOCK_GEAR rows can only grow AT THE END. Changing the text of an existing row is fine; inserting or deleting a row is not.
   - DKEYS has exactly one key per DUNGEONS row, in the same order.
4. `SKILL_KEYS` never changes.
5. **Kestrik's optional keys, when present, have the shape in "Kestrik's talents, professions, gear and dungeons".** Checked: `talents.TREES.druid` is 3 well-formed trees and every prerequisite names a druid talent; every `BUILD_DEFS` entry with `cls: "druid"` has a key, a label and an order that exists, spends only talents from `TREES.druid`, never more points than a talent has ranks and never more than 51; `gear.GEAR_SHEETS.K` has `left`, `right`, `bottom`, every pick has its required fields and a `gk` id that is unique and listed in `GEAR_EXTRA_IDS`; `dungeons.DUN_NOTES_K` is an object whose keys are all in `DKEYS`; `dungeons.STAT_WEIGHTS` is `{character: {stat: number}}`; every `LOOT[].for` is a list made of `"C"`, `"V"`, `"K"`, `"D"`, `"P"`; `characters.CHAR_PROFS.K` lists only `PROFS` keys. The reason for a rejected feed is in `/api/status` under `feed.last_error`.
6. **`professions.PROFS[].by_char`, when present, has the shape in "Per-character profession texts".** Checked: it is an object keyed only by `"C"`, `"V"`, `"K"`, `"D"`, `"P"`; each entry holds only `notes`, `notes_extra`, `why`, `checked`, `pins`; the two note lists are non-empty lists of non-empty strings; `why` and `checked` are non-empty strings; every pin has a number `at` from 0 to 300, a `label` and a `tip`.
7. **Drazhul's optional keys, when present, have the shape in "Fourth character: Drazhul".** Checked: `characters.CHARS[3]` and `characters.CHAR_PROFS.D` come together (one without the other is rejected); `CHARS[3]` has a `name` and a `line`, and `color`, `classIcon`, `role`, `profs`, `racials` are well formed when present; `CHAR_PROFS.D` lists only `PROFS` keys; a `for` on a `BUILD_DEFS` entry is `"C"` or `"D"` and sits on a warlock build; a `for: "D"` build is not `primary`, its `then` names a build key and its order exists; a `for` on a `MACROS` entry is `"C"` or `"D"` and sits on a macro with spec `aff`, `demo` or `both`; `talents.PATH_NODES_D` is a non-empty list of `{lv, at, spec, icon, title, body}`.
8. **`dungeons.DUN_MORE`, when present, has the shape in "Longer dungeon notes".** Checked: it is an object whose keys are all in `DKEYS`; each value is a non-empty object keyed only by `"C"`, `"V"`, `"K"`, `"D"`, `"P"`; each of those is a non-empty text, or a non-empty list of `{name, text}` with non-empty strings, no dungeon named twice, and no other keys except ones that start with an underscore (`_source`, `_date`).
9. **`gold`, when present, has the containers in "Gold farms".** Checked, loosely on purpose: `gold` is an object; `sell_rules`, `farms`, `avoid` and `conflicts` are lists of objects; every farm has a `name`; a farm's `coords`, `items` and `fits` are lists of objects; `fits[].who` is `"C"`, `"V"`, `"K"`, `"D"` or `"P"`; `later_60` is an object whose `farms` is a list of objects. Fields the page does not know are never an error.
10. **Osric's optional keys, when present, have the shape in "Fifth character: Osric".** Checked, loosely on purpose: `characters.CHARS[4]` and `characters.CHAR_PROFS.P` come together (one without the other is rejected); `CHARS[4]` has a `name` and a `line`, and `color`, `classIcon`, `role`, `profs`, `racials` are well formed when present; `CHAR_PROFS.P` is a list of short keys (they need not be `PROFS` keys); `osric` is an object; `seals`, `auras`, `trainer`, `macros`, `tuning`, `conflicts`, `sources` and `builds` are lists of objects; `status`, `primary`, `at_level`, `rotation`, `blessings`, `trainer_src`, `stats`, `gear`, `macros_note` and `dungeons` are objects; `primary.order` and every `builds[].order` are lists of objects; the six `rotation` lists are lists of texts; `gear.keep_now`, `weapons`, `shields` and `other` and `blessings.group` are lists of objects; every macro has a `title` and a `code`; every `osric.dungeons` key that does not start with an underscore is in `DKEYS` and holds a non-empty text; `gold.gathering` is an object, its `mining`, `herbalism`, `sell` and `conflicts` are lists of objects, and its `for` is a character letter. Fields the page does not know are never an error.
11. **`watch`, when present, has the shape in "Buffs and cooldowns to watch".** Checked, loosely on purpose: `watch` is an object; `C`, `V`, `K`, `D` and `P`, when present, are objects; `level` is a number or `null`; `rows` is a list of objects; every row has a `name` and a `type` of `"buff"`, `"debuff"`, `"proc"` or `"cooldown"`; `from_level` and `until_level` are numbers when present; a row's `track`, when present, is an object whose `how` is `"aura"`, `"cooldown"`, `"pet"`, `"totem"`, `"weapon"` or `"item"`, whose `names` is a non-empty list of names and whose `ids` is a list of whole numbers. Unknown fields are fine.

## Writing rules (the checker can't see these, so they're on you)

- Every claim keeps its source and the date read, exactly as your standing rules say. Official / Unofficial tags and the pre-launch tags (`PRE_MARKS`) stay as they are.
- Never rename a key or change a structure; add fields if needed, the page ignores unknown ones.
- One commit per research run, message `research: <date> <one-line summary>`, only `wowf-data.json` changes (plus this contract if Jason updates it). Page changes go in their own commits (below).
- Never put anything personal, tokens or links with credentials in the file. The repo is public.

## Page code (v2, 2026-11-03)

The Bot owns the Command Table's look and features. The page source is in `site/`; Claude owns the server, the build, game sync and the safety checks on the EliteDesk.

### What you may edit

- `site/src/*.tsx` (and `.ts`, `.css`, `.json` next to them): `app.tsx` is the page, `kit.tsx` the building blocks, `main.tsx` the bootstrap.
- `site/public/*`: `index.html`, plus images, icons and font files the page uses (`.png .jpg .webp .avif .gif .svg .ico .woff .woff2 .css .js .json .txt .webmanifest`). Real image files are fine now; put them here and load them by path, for example `/icons/bloodlust.avif`.
- Nothing else in `site/`. The build refuses `package.json`, lockfiles, `tsconfig.json`, `.npmrc` and any other file type, and never runs npm with anything from this repo. Dependencies are fixed by Claude: React 18.3.1, react-dom 18.3.1, esbuild 0.24.2.

### Rules the build checks (a change that breaks one is not built, and the page stays as it was)

1. `site/src/main.tsx` and `site/public/index.html` exist; `index.html` loads `/app.js` and keeps `<div id="root">`.
2. The bundle only imports files in `site/src`, the seed data `../../wowf-data.json` (from `main.tsx`), `react`, `react-dom/client` and `react/jsx-runtime`. No other packages, no paths outside `site/src`.
3. It compiles with: `esbuild site/src/main.tsx --bundle --minify --format=esm --splitting --outdir=<out> --entry-names=app --chunk-names=chunk-[hash] --loader:.json=json --jsx=automatic --target=es2020 --tsconfig-raw={}`. No other loaders or plugins exist.
4. `site/public` must not contain `app.js`, `chunk-*` or `wf-guard.js` (those names belong to the build and the server). `site/` stays under 20 MB, 8 MB per file.

### Rules the page must keep (the browser enforces some, the rest are on you)

- **`WF_DATA` and `WF_STORE` keep working.** `main.tsx` loads `/data/wowf-data.json` into `globalThis.WF_DATA` (the bundled seed is the fallback) and saved progress into `globalThis.WF_STORE` = `{initial, online, save(part, value), onStatus(fn)}` before `app.tsx` loads. `app.tsx` reads every research constant from `WF_DATA` and saves through `WF_STORE.save("st" | "first", value)`. Keep those names and shapes; the server stores whatever `WF_STORE` sends in `/api/state`, and game sync writes `st.lvV`, `st.lvC` and `st.sk` into it.
- **Keep the `Guard` error boundary around `<App />` in `main.tsx`**, and keep the `report("boot", ...)` call in its `catch`.
- **Network:** the page may call only its own `/api/*` and `/data/*`. The server sends a Content-Security-Policy, so anything else is blocked in the browser: no external scripts at all, styles and fonts only from Google Fonts (`fonts.googleapis.com`, `fonts.gstatic.com`), images only from the page's own files, `data:` or `blob:`. Links (`<a href>`) to Wowhead and others are fine, they are navigation, not loads.
- No `eval` or `new Function` (also blocked).
- Nothing personal, no tokens: the repo is public.

### Component names the kit provides (`site/src/kit.tsx`)

Write the same component calls you use on the canvas, imported from `./kit` instead of `grok/canvas`:
`Page`, `Section`, `Text`, `Callout`, `Table`, `Status`, `Rows`, `Properties`, `Grid`, `Segmented`, `Steps`, `LinkCards`, `TableOfContents`, `BulletList`, `Toggle`, the hook `useGrokTheme`, React's `useState`, `useEffect`, `useMemo`, the type `ReactNode`, and `KIT_CSS` (the kit's stylesheet, injected by `main.tsx`). `Checklist` is not in the kit (the page imports the name but never uses it); add it to `kit.tsx` before using it. You may restyle or extend the kit; keep the existing props working or update every call site in the same commit.

### How a change goes live, and how rollback works

1. Commit to `main` touching only `site/`, message `page: <date> <one-line summary>`. One logical change per commit.
2. The EliteDesk checks the repo every 15 minutes. If the `site/` folder changed, it builds it. A data-only commit never rebuilds the page.
3. **Build fails:** the old page keeps serving, the error is recorded, and that exact `site/` content is not tried again. Push a fix as a new commit.
4. **Build passes:** it goes live; the previous build is kept.
5. **Crash in the browser:** the server adds a small crash reporter to every page load. For 72 hours after a build goes live, an uncaught error, a crash caught by `Guard`, a failed start, or nothing rendered into `#root` within 15 seconds switches the page back to the previous build, and the page reloads once. That `site/` content is then never rebuilt; push a fix. (Unhandled promise rejections are logged, not rolled back.)
6. `http://192.168.1.205:8484/api/status` (home network only) shows it all under `site`: `live` (commit, message, when), `last_build` (ok or the error), `last_rollback` (from, to, reason), `last_client_error`, `last_clean_load`. Jason or Claude can paste it to you.

### Check before you commit (if your sandbox has Node)

In a scratch folder outside the repo clone: `npm init -y && npm install react@18.3.1 react-dom@18.3.1 esbuild@0.24.2`, then copy the repo's `site/` and `wowf-data.json` into it and run the rule 3 command from that folder. If it compiles, the EliteDesk build will too. If you can't run Node, read your diff for missing imports, renamed components and broken JSX before committing; a failed build costs nothing but time, the page stays up.

## Third character: Kestrik (added 2026-11-17)

Kestrik Galecrest is a Feral druid. His internal key is `K` (Corvin is `C`, Zanjiro is `V`). The page shows him only when all of these exist, so never remove or rename them:

- `characters.CHARS[2]` (his card; `CHARS[0]` stays Zanjiro and `CHARS[1]` stays Corvin) and `characters.CHAR_PROFS.K` (a list, may be empty).
- `trainers.TRAINER_RAW.druid` and `trainers.TRAIN_SRC.druid`.
- `rotations.ROT.cat`, `.bear`, `.caster`, each with `quest` and `dungeon`.
- `naga.NAGA.cat`, `.bear`, `.caster` and `naga.NAGA12.cat`, `.bear`, `.caster`.

His forms are his specs. Each form has its own main bar in game, so each has its own rotation and Naga plate. The spec keys are `cat`, `bear` and `caster`.

**Fixed plates.** A druid plate does not follow rotation order. `naga.NAGA[form].auto` has `"fixed": true` and every `pool` entry has a `slot`: 1 to 6 are Naga 1 to 6, 7 to 12 are Shift+Naga 1 to 6 (Naga 7 to 12 on the 12-button plate), 13 to 18 are the 12-button plate's Shift layer. Two entries may share a slot: the newest one he has learned shows (`lvl`), and a slot with nothing learned shows its first entry greyed with its level. Keep the same job in the same slot across the three forms (heal on 6, Bear key on 7, Cat key on 8, travel on 12). `covers` works as on the other plates: it gives a rotation step its key number.

**Macros.** `spec` is `cat`, `bear` or `caster` for one form, or `druid` for a macro that sits on every bar. `bind` names pool keys, as for the other characters.

**Talent trees, professions, gear and dungeons.** The page reads them since 2026-11-17, all from optional keys: see "Kestrik's talents, professions, gear and dungeons" below for the exact keys and shapes. A section whose keys are missing shows one line. `SKILL_KEYS` still never changes.

**State.** His level is `st.lvK` (game sync writes it, like `lvV` and `lvC`), his profession skills are `st.sk["K:<PROFS key>"]`. The view name is `K`, the link is `#kestrik`, and `#all` is the same as `#both`.

**Trainer source tag (optional, added 2026-11-17).** `trainers.TRAIN_SRC[cls].tag` is a short source line shown under trainer levels above 30, for example "talentsforever, read Nov 17". Without it Kestrik's card shows the full `label` and the other two keep "wowforever.one, read Oct 30".

## Kestrik's talents, professions, gear and dungeons (page side added 2026-11-17)

Every key in this section is optional. Each of these four sections of his view shows its content when its keys exist and one line ("not on the table yet") when they do not. Nothing here changes a key for Corvin or Zanjiro. The checker rejects a feed where one of these keys is present in the wrong shape (rule 5), and the page ignores a broken key on top of that.

### Talent trees and Next ding

| Key | Shape |
|---|---|
| `talents.TREES.druid` | Exactly 3 trees, in the order Balance, Feral Combat, Restoration. Same shape as the other classes: `{name, icon, t}`, each talent in `t` is `[name, row, col, max, icon, need, isNew, rank 1 text, max rank text]`. `row` and `col` start at 0. `need` is the exact name of a prerequisite talent of the same class, or `""`. `isNew` is 1 for a talent new in Forever, else 0. The grid grows when a tree has more than 7 rows or 4 columns. An icon that is not in the page's embedded sprite shows as two letters. |
| `talents.ORDERS.<name>` | A leveling order, `[[talent, points], ...]`; the first point is level 10. You choose the names, for example `feral_moba` and `feral_iv`. Every talent is spelled exactly as in `TREES.druid`, never more points than the talent has ranks, 51 points at most. |
| `talents.STATIC.<name>` | Same shape, for a level 60 final build (all points shown, no slider). |
| `talents.BUILD_DEFS` entries | `{key, label, cls: "druid", seq or fixed, src, date, url, blurb}`, optional `tag`, `short`, `primary`. `seq` names an `ORDERS` entry, `fixed` a `STATIC` entry. `short` is the name in the Next ding guide picker ("Mobalytics"); without it the label up to its first " (" is used. `primary: true` marks the order Kestrik follows (since 2026-11-21 that is `feral_wh`, Wowhead, on Jason's word: do not move it without his say); without it the first druid leveling build in the list is his default. Only one druid build carries it. When it moves to another order, a guide pick saved under the old default resets to the new one once (the page keeps the default it was saved under as `planK` in the saved guide), and he can still pick another guide afterwards. Point `ROT.cat`, `bear` and `caster` `seq` at the same order, so talent steps keep following the guide picked in Next ding. Respec plans (`respec_at`, `before`, `then`) work as for the warlock. `path` is not supported on a druid build. |
| `talents.WHY["druid:<talent>"]` | One line shown under his next talent point. The `druid:` prefix is required, because talent names repeat across classes (Nature's Swiftness). Without an entry the talent's own text shows. |
| `talents.TREE_SRC.druid` | Short source line in the planner header, for example "talentsforever calculator, client 70755, read Nov 17". |
| `page_lists.talents_druid_bullets` | `[string]` or `[{text, _source?, _date?}]`, folded under the planner as "Feral notes". |

What the page does with them: Kestrik gets his own class button and build pills in Talent trees, and the slider follows `st.lvK`. Next ding shows his next talent point from the picked guide; two or more druid leveling builds give him a guide picker like the other two. His rotation steps may use `talent` (and `at`) in place of `lvl`, with `ROT.<form>.<mode>.seq` naming the druid order, exactly as the other classes do; a step with a plain `lvl` keeps working.

`PATH_NODES` is Corvin's leveling path only. Do not add entries for Kestrik.

### Professions

- Game sync saves his skills as `st.sk["K:lw"]`, `st.sk["K:skin"]`, `st.sk["K:fa"]`, `st.sk["K:cook"]`. They sit outside `SKILL_KEYS`, which still never changes. For Kestrik the server saves every profession the game reports that has a `professions.PROFS` entry.
- `characters.CHAR_PROFS.K`: a list of `PROFS` keys in display order. While it is empty the page shows every profession he has a synced skill for, so the section works without it. `["lw", "skin", "fa", "cook"]` fixes the order.
- `characters.CHARS[2].profs`: optional, `[{name, icon, skill, next}]` as for the other two (`name` must equal a `PROFS` name). While it is empty his character card builds the list from `PROFS`.
- His Leatherworking, Skinning, First Aid and Cooking use the existing `PROFS` routes and trainer rows, the same data Zanjiro's use. Texts that are wrong for a druid are fixed in `PROFS[].by_char.K` (see "Per-character profession texts"): since 2026-11-17 his Leatherworking has the Brawler's patterns as a note and pins, his First Aid has its own notes and his Cooking its own "why". There is no per-character route yet; if a shared step itself is wrong for him, report it.
- A profession without a `PROFS` entry (Fishing, Herbalism) is neither saved nor shown.

WF2 backup codes carry skills outside `SKILL_KEYS` in an optional `x` object, for example `{"K:lw": 63}`. Codes without it import as before.

### Gear sheet

`gear.GEAR_SHEETS.K` is `{left: [slot, ...], right: [slot, ...], bottom: [slot, ...]}` with the same slot and pick shape as `GEAR_SHEETS.sham`. Use these slot names, so the scores line up with what he wears:

- `left`: Head, Neck, Shoulder, Back, Chest, Shirt / Tabard, Wrist
- `right`: Hands, Waist, Legs, Feet, Ring 1, Ring 2, Trinket 1, Trinket 2
- `bottom`: Main hand (2H), Off hand, Idol

A slot is `{slot, picks: [...], none?}`; `none` is the short text of an empty slot. A pick needs `id`, `lv` (text such as "20-29" or "30+"), `from` and `to` (numbers), `name`, `item` (the exact item name) and `src` (short source text). Everything optional on the other sheets works here too: `how`, `faction`, `faction_basis`, `_source` (list), `_date`, `source_type`, `confirmation`, `alts`, `stats`, `classic_drop_estimate` and the rest.

Tick ids: every pick id on his sheet starts with `gk` (`gk1`, `gk2`, ...), is used by one pick only, and is listed in `gear.GEAR_EXTRA_IDS`. Like every gear extra id it can be added but never removed or reused: when a pick leaves the sheet, its id stays in `GEAR_EXTRA_IDS`. There is no `DRUID_GEAR` row list; the sheet is the only place his picks live.

`gear.ITEM_INFO["Item Name"] = [icon, quality]` for each new item, added at the end. Without an entry the pick shows two letters and "Quality not listed".

`page_lists.gear_note_druid` `{text}`: one sentence under his sheet saying where the picks come from. The page adds the sentences about the how-to panel and the score itself. His sheet shows no pre-launch tags; those mark picks that came from the Oct 22 notes.

### Dungeon gear and dungeon notes

- `dungeons.LOOT[].for`: list `"K"` to show a row for Kestrik, for example `["K"]` or `["V", "K"]`. A row with no `for` means Corvin and Zanjiro only, so an existing leather row needs `"K"` added before he sees it. The value must be a list.
- `dungeons.STAT_WEIGHTS.K`: `{stat: points}` as for the other two; it replaces the page's defaults for him. The defaults are placeholders, not sourced: `dps` 10, `str` 2, `agi` 2, `ap` 1, `sta` 1, `crit` 20, `hit` 12, `int` 0.2, `spi` 0.2, `mp5` 0.3, `hp5` 0.3, `armor` 0.02. Send a full set with a cited Forever source. Sending `STAT_WEIGHTS` with only `K` in it leaves the other two on their defaults.
- `dungeons.DUN_NOTES_K`: `{"<DKEYS key>": "note text"}`, his one-line note per dungeon. `DUNGEONS` rows keep exactly their four columns (name, levels, Zanjiro's note, Corvin's note); never add a fifth. A dungeon without an entry shows no note.
- Tick ids: his "Cleared" ticks are `dk<DKEYS key>` (`dk0`, `dkgnomer`). The page builds them from `DKEYS`, so there is nothing to add, but no other tick id may start with `dk`.
- Slot names: `Idol` and `Relic` count as the Ranged slot, `Polearm` as Two-Hand.
- `PRESETS` and `PRESET_BASE` are Zanjiro's totem presets. Nothing for Kestrik goes there.

### When each section shows for him

| Section | Shows when |
|---|---|
| Talent trees, and the talent point in Next ding | At least one druid leveling build (`seq`) is usable |
| Professions | `CHAR_PROFS.K` has entries, or game sync has saved a skill for him |
| Dungeon gear | At least one `LOOT` row lists `"K"`, or `DUN_NOTES_K` has an entry |
| Gear and dungeons | `GEAR_SHEETS.K` is valid, or `DUN_NOTES_K` has an entry |

## Fourth character: Drazhul (added 2026-11-21)

Drazhul Fellbrand is an Orc warlock, the second warlock next to Corvin. His internal key is `D`. He follows Corvin's plan (the one `primary` warlock build), so he reuses the warlock data and needs almost nothing of his own. The page shows him only when both of these exist, so add them together and never remove or rename them:

- `characters.CHARS[3]`: his card, the same shape as the other three (`name`, `color`, `classIcon`, `line`, `role`, `level`, `profs`, `racials`). `CHARS[0]` stays Zanjiro, `CHARS[1]` Corvin, `CHARS[2]` Kestrik. `name` and `line` are required; `color` defaults to the warlock colour, `classIcon` to `classicon_warlock`, `role` to "Alt". `profs` may be `[]`: his professions then come from `CHAR_PROFS.D` or the game sync, as for Kestrik.
- `characters.CHAR_PROFS.D`: a list of `PROFS` keys. It may be empty; while it is empty the page shows every profession the game sync has reported a skill for.

Until both are in the feed, the page is the three-character page: no chip, no card, `#drazhul` does nothing.

**What he reuses, with nothing to add.** `talents.TREES.warlock`, the warlock orders and builds, `rotations.ROT.aff` and `.demo`, `naga.NAGA` and `naga.NAGA12` `aff` and `demo`, every macro with spec `aff`, `demo` or `both`, `trainers.TRAINER_RAW.warlock` and `TRAIN_SRC.warlock`, the gear sheet `gear.GEAR_SHEETS.lock`, the Corvin column of `DUNGEONS` (the fourth), and Corvin's `LOOT` rows.

**One warlock at a time on the shared boards.** Talents, Rotations, Naga binds, Macros and the leveling path are one board per class. In Drazhul's view (`#drazhul`) they read his level, his picked guide and his plan. In every other view, All included, they show Corvin, the main. Next ding, the character card, Dungeon gear, the gear sheet and Professions are per character in every view.

**`for` on a warlock build.** A `talents.BUILD_DEFS` entry with `cls: "warlock"` may carry `for: "C"` or `for: "D"` (a string, not a list). Left out, both warlocks use the build: that is every warlock build in the feed today, and none of them needs an edit.

- A `for: "D"` build is his alone: Corvin never sees it in the talent planner or in Next ding. A `for: "C"` build is Corvin's alone.
- His own first half of the plan: add a build with `for: "D"`, `then: "<key of the main build>"`, a `respec_at` and its own `seq`. It replaces the shared first half for him, in Next ding, the talent planner and the talent levels on Rotations and Naga, and the shared first half disappears from his planner. The main build keeps its `before` pointing at the shared (Corvin's) first half; nothing on the main build changes.
- `primary` stays on the one build both follow. A `for: "D"` build cannot be `primary`: the checker rejects it. If he should ever follow a different plan than Corvin, ask Claude first.
- The in-game War Table addon goes by class, so it keeps showing Corvin's plan on the warlock board for both. `for: "D"` builds are left out of the addon's data.

**`for` on a warlock macro.** A `macros.MACROS` entry with spec `aff`, `demo` or `both` may carry `for: "C"` or `for: "D"` (a string). Left out, both warlocks get the macro. A `for: "D"` macro (an Orc racial, for example) shows in the Macro book and on Naga buttons only in his view; a `for: "C"` macro never shows in his view. `for: "D"` macros are left out of the in-game addon's data, so Corvin's bars never get one.

**Leveling path.** He reads `talents.PATH_NODES` at his own level; "Corvin" in a node's title or body reads "Drazhul" for him. Text that is Corvin's alone (the 4 Suppression points he already spent) still shows, so send `talents.PATH_NODES_D` when a node should read differently for him: optional, the same shape as `PATH_NODES`, and it replaces the whole list for him. The respec banner in his Next ding takes its text from the node whose `at` equals the respec level.

**Section captions.** `captions_D` is an optional top-level object, section id to caption string, like `captions`. In his view a caption there replaces the shared one; a section without an entry keeps the shared caption. Today's shared captions for `path`, `builds`, `rotations`, `naga` and `macros` name Corvin.

**Build labels.** A build label that says "Corvin's plan" reads "Drazhul's plan" in his view; the page swaps the name. Labels need no edit.

**Gear and loot.** His sheet is `GEAR_SHEETS.lock` with his own ticks. A `dungeons.LOOT` row is his when its `for` lists `"D"` or `"C"`, or when it has no `for`; so Corvin's rows need no edit, and `"D"` alone is for a row only he should see. He scores with `dungeons.STAT_WEIGHTS.D` when it exists, else with Corvin's set (`STAT_WEIGHTS.C` or the page's warlock defaults). Equipped gear comes from his own game sync.

**Professions.** `professions.PROFS[].by_char.D` holds his own texts, the same five optional fields as for the others.

**State.** His level is `st.lvD`, his profession skills are `st.sk["D:<PROFS key>"]` (outside `SKILL_KEYS`, which never changes), his guide pick is `guide.warlockD`. His dungeon ticks are `dd<DKEYS key>` and his gear ticks `D.<pick id>`; the page builds both, so there is nothing to add. In a WF2 save code his level is the short field `w` (left out while he is level 1; a code without it loads him at level 1). The view name is `D` and the link is `#drazhul`.

**Game sync.** The PC1 watcher tells characters apart by name only, never by class: a character whose name starts with "Drazhul" is sent as `D`, one whose name starts with "Corvin" as `C`. The server saves his level, his equipped gear and every profession that has a `PROFS` entry.

## Longer dungeon notes, hidden until clicked (added 2026-11-23)

The one-line dungeon notes stay exactly where and as they are: `DUNGEONS` keeps its four columns (name, levels, Zanjiro's note, the warlocks' note) and `DUN_NOTES_K` stays `{DKEYS key: one line}`. Never put a list or an object in either, and never add a fifth column. Longer notes go in one new optional key, and the page shows them only after a click.

`dungeons.DUN_MORE` is an object keyed by `DKEYS` key, then by character letter:

```json
"DUN_MORE": {
  "2": {
    "K": "Abolish Poison on the Fang packs.\nSleep is a magic effect: you cannot remove it.",
    "C": "Fear is a wipe here. Seduce the Druids of the Fang only."
  },
  "10": {
    "K": [
      { "name": "Uldaman", "text": "Poison on the scorpids." },
      { "name": "Zul'Farrak", "text": "Remove Curse on the witch doctors.", "_source": "https://...", "_date": "2026-11-23" }
    ],
    "C": [ { "name": "Uldaman", "text": "Banish the earth elementals." } ]
  }
}
```

- **Letters.** `K` is Kestrik, `C` Corvin, `D` Drazhul, `V` Zanjiro, `P` Osric (since 2026-12-06; see "Fifth character: Osric"). Drazhul reads his own entry when a row has one, else Corvin's, so write `C` once for both warlocks and add `D` only where his note differs.
- **Two shapes.** A text is one block. A list of `{name, text}` is for a row that groups several dungeons ("Uldaman → BRD", key `10`, and "Strat · Scholo · LBRS/UBRS · DM", key `11`): one entry per sub-dungeon, shown under its name. This is how those rows get per-dungeon notes; there are no new `DKEYS` and the rows are not split. `name` is free text (use the dungeon's name as the shaman's `PRESETS` sub-entries do, so the three read alike), each name once per list.
- **Text.** Plain text. A line break (`\n`) in the text is a line break on the page. No HTML, no Markdown. Keys that start with an underscore (`_source`, `_date`) are allowed on a list entry and are not shown.
- **What the page does.** In "Gear and dungeons" the note cell keeps its one-liner and gets a small button under it ("More", or "3 dungeons" for a list); a click opens a card under the table and "Hide" closes it. In "Dungeon gear" the same text sits behind "More notes" under the dungeon's one-line note. A row and character with no entry looks exactly as before.
- **Keep the one-liner.** The button sits under the one-line note, it does not replace it. A row with only a `DUN_MORE` entry and an empty one-liner shows just the button. For Kestrik a row needs at least one `DUN_NOTES_K` entry somewhere in the feed for his column to exist at all.
- **Size.** The feed limit is 2 MB in total. These notes are text, so there is room, but keep each one to what he reads at the instance door.

## Gold farms (page side added 2026-11-30)

`gold` is an optional top-level section. The page draws it as its own section after Professions, with a "Gold" link in the sticky bar, when `gold.farms` holds at least one farm with a `name`. Without it the page shows nothing for gold. The page reads it loosely: a missing part is skipped, a field it does not know is ignored, and nothing in it is ticked or saved, so there are no tick ids here and none may be invented.

What the page reads:

| Key | How it shows |
|---|---|
| `title`, `lead` | Section heading and caption. `captions.gold` replaces the caption when present. |
| `last_checked` | "Last checked <date>" at the top of the board. |
| `sell_rules[]` `{rule, detail, _source, _date, _tag}` | `rule` visible with its tag, source and date; `detail` behind "Detail". |
| `farms[]` | One card each, numbered in the order given. Visible: `name`, `zone`, `_tag`, `levels`, who it fits, `gph` with `gph_source` and `gph_date`, the items, `loot`, `place`, the coordinates, the farm's `_source` and `_date`. Behind a click: `gph_note` ("About this figure"), `horde` ("Getting there on Horde"), `nearby`, `note`. `key` is only used to tell cards apart. |
| `farms[].items[]` `{name, sell, why, _source, _date, _tag}` | `name` and `sell` visible with the tag, source and date; `why` behind "Why". |
| `farms[].coords[]` `{text, _source, _date, _tag, _note}` | Every entry is shown with its source and date. With more than one, a line says the sources differ; the page never picks one. |
| `farms[].fits[]` `{who, name, note}` | `who` is `C`, `V`, `K`, `D` or `P`. One chip per character (the page's own name for him, not `name`). In that character's own view his chip is lit and his `note` is visible; all notes sit behind "Who it fits, and why". |
| `avoid[]` `{name, when, why, _source, _tag}` | `name`, "since `when`", tag and source visible; `why` behind "Why". |
| `later_60` `{lead, farms[], note, _source, _date, _tag}` | One fold, closed by default. Each farm: `name`, `zone`, `levels`, `gph`, `who`, `horde`. |
| `conflicts[]` `{what, detail, _source, _date, _tag}` | One fold, "Sources disagree (n)", closed by default. |
| `gathering` | Osric's Mining and Herbalism plan; see "Fifth character: Osric". |
| `_source`, `_date` on `gold` | "Section sources" at the bottom. |

- **Not shown.** `watch` is your own upkeep rule and is left off the page on purpose. Put anything Jason should read in `lead` or in a farm.
- **Sources.** `_source` is one string: several sources separated by " ; ". Each URL shows as a link named after its site, and words that are not a URL stay as words. `_date` shows as written.
- **Tags.** `_tag` shows as written. A tag that starts with "Official" is green, every other tag is grey, so start a tag with the stronger claim only when it covers the whole entry.
- **Text.** Plain text, no HTML or Markdown. An em dash is shown as a colon or a comma, as in the dungeon notes; write without them.

## Fifth character: Osric (added 2026-12-06)

Osric Palebrand is an Undead Protection paladin with Mining and Herbalism. His internal key is `P`. No other character is a paladin, so he shares no board: his whole view is drawn from one top-level section, `osric`, plus `gold.gathering`. The page shows him only when both of these exist, so add them together and never remove or rename them:

- `characters.CHARS[4]`: his card, the same shape as the other four. `CHARS[0]` stays Zanjiro, `CHARS[1]` Corvin, `CHARS[2]` Kestrik, `CHARS[3]` Drazhul. `name` and `line` are required; `color` defaults to the paladin colour `#F58CBA`, `classIcon` to `classicon_paladin`, `role` to "Alt". `level` is the level the page starts him at until a level is saved (see State).
- `characters.CHAR_PROFS.P`: a list of short profession keys, today `["mine", "herb"]`. They are not `PROFS` keys and need no `PROFS` row: Mining and Herbalism have no route, the card shows a skill bar for each, and the gathering plan sits in `gold.gathering`.

Without both, the page is the four-character page: no chip, no card, `#osric` does nothing.

**His view (`#osric`).** Next ding, his card, then his own sections in this order: Talent plan, Rotation, Macros, Trainer, Stats and gear, Dungeons, Tuning and sources, then Gold and the shared reference sections (Addons, Meta board, Patch feed, Saves). The shared class boards (talent planner, Rotations, Naga, Macro book, leveling path, gear sheet, Professions) are not drawn in his view, and nothing of his is drawn on them in the other views. The All view adds his Next ding and his card. Nothing in `osric` is ticked or saved, so there are no tick ids here and none may be invented.

**How the page reads `osric`.** Loosely, like `gold`: a missing part is skipped and a field it does not know is ignored.

| Key | How it shows |
|---|---|
| `title`, `lead`, `last_checked` | Heading, caption and "Last checked <date>" of the talent plan. |
| `status` `{text, _tag, _date}` | An orange note at the top of the plan (a read gap, for example). |
| `primary` `{label, href, summary, order[], order_note, _source, _tag, _date}` | The guide he follows. It is the first choice in the guide picker. |
| `builds[]` `{key, label, href, updated, order[], note, _source, _tag, _date}` | Reference guides, one picker entry each. `key` only tells them apart. |
| `order[]` `{lv, talent, rank, why, _source, _note}` | One row per step. `lv` is a level or a range as text ("22-26" or "27"). The row whose range holds his level is marked "You are here · level N" by the page, rows below his level are dimmed as done. `why` sits behind "Why", `_source` and `_note` behind "Where this row comes from". Do not write "YOU ARE HERE at 23." into `why`: the page marks the row itself and strips that opening if it is there. |
| `at_level` `{lv, text, _source, _date}` | Shown open while his level equals `lv`; behind a fold once he has moved on. Refresh it when he levels. |
| `rotation` `{prepull, solo_single, solo_aoe, dungeon_single, dungeon_aoe, mana}` | Six numbered priority lists of plain texts, in the order written. `runners` is one text. `_source`, `_date`, `_tag` on `rotation` show under the block. |
| `seals[]` `{name, lv, use}`, `auras[]` `{name, lv, when}`, `blessings.group[]` `{name, lv, on}` | One row each with a level chip. A row above his level is greyed. `lv` is a number, or text when it is not one level. A row with only `_note` shows as a small note. `blessings.self` and `blessings.note` are texts. |
| `trainer[]` `{lv, spells}` | `lv` is a number. The next five visits from his level are shown, the first marked "Next visit" (or "Train now" when it is his level); later and earlier visits sit behind folds. A row with only `_note` shows as a note. `trainer_src` `{_source, _date, _tag}` shows under the list. |
| `stats` `{leveling, balanced_60, moba, official}` | Texts, each with its label. |
| `gear.keep_now[]` `{item, slot, why}` | Visible. |
| `gear.weapons[]`, `shields[]`, `other[]` `{lv, item, from, note}` | `lv` is a number or text. An item above his level is greyed. `gear.notes` is a text behind a fold. |
| `macros[]` `{title, lvl, code, does, _source, _date}` | One card each with a Copy button and a length count against 255. `does` sits behind "What it does". `lvl` is the level the spell is learned (a number, or text such as "talent (37 Icy Veins / 25 Mobalytics)"); a macro whose `lvl` number is above his level moves to a "For later" row. `macros_note` `{text, _tag, _date}` shows above them. |
| `dungeons` `{<DKEYS key>: text, _note, _source, _date, _tag}` | One row per dungeon in `DUNGEONS` order, the text behind a "More" button. `_note` sits behind "How these notes were made". |
| `tuning[]` `{text, status, _tag, _source, _date}` | Visible with the tag. An entry whose `_tag` or `status` says "not live", "pending" or "announced" is also shown in Next ding as waiting. |
| `conflicts[]` `{topic, a, b, _date}` | One fold, "Sources disagree (n)". |
| `sources[]` `{title, href, date, note}` | One fold. |

**Icons.** The page picks an icon from the spell name in `name`, `title`, `talent` or `item`. To choose one yourself, put `icon` on the row: it wins when the name is in the sprite, and is ignored otherwise. Paladin icons in the sprite (set E, from position 264): `classicon_paladin`, `spell_holy_sealoffury`, `spell_holy_righteousfury`, `spell_holy_crusaderstrike`, `spell_holy_innerfire`, `spell_holy_sealofmight`, `spell_holy_fistofjustice`, `spell_holy_layonhands`, `spell_holy_sealofprotection`, `spell_holy_divineintervention`, `spell_holy_purify`, `spell_holy_renew`, `spell_magic_magearmor`, `spell_holy_magicalsentry`, `spell_holy_sealofwisdom`, `spell_holy_sealofvalor`, `spell_holy_flashheal`, `spell_holy_holybolt`, `spell_holy_auraoflight`, `spell_holy_devotionaura`, `spell_holy_mindsooth`, `spell_holy_blessingofprotection`, `ability_defend`, `spell_holy_excorcism_02`, `spell_holy_sealofwrath`, `spell_holy_righteousnessaura`, `spell_holy_healingaura`, `spell_holy_holysmite`, `spell_holy_turnundead`, `spell_holy_greaterblessingofkings`, `spell_holy_mindvision`, `trade_mining`, `spell_nature_naturetouchgrow`, `trade_herbalism`, `inv_shield_06`, `spell_holy_persuitofjustice`, `spell_holy_retributionaura`, `ability_rogue_ambush`, `spell_magic_lesserinvisibilty`, `spell_holy_blessingofstrength`, `inv_sword_08`, `ability_golemthunderclap`, `spell_holy_devineaegis`. `ability_thunderbolt`, `spell_frost_windwalkon` and `ability_parry` were already in the page and work too. The page guesses Pursuit of Justice, Benediction, Conviction, Precision, Anticipation, Reckoning, Sacred Arbiter, Divine Strength and Holy Conduit from the talent name. Ask Claude for a missing one by its Wowhead icon name.

**Dungeon notes: two homes, one wins.** For each dungeon the page reads `dungeons.DUN_MORE.<key>.P` first and `osric.dungeons.<key>` only when there is no `P` entry. So moving a note from `osric.dungeons` to `DUN_MORE.P` changes nothing on the page, and both may exist while you move them. `P` in `DUN_MORE` takes a text or a list of `{name, text}`, like the other letters.

**Gathering.** `gold.gathering` `{for, title, lead, mining[], herbalism[], at_his_level, trainers, best_sellers_30_45, sell[], perk, prices_note, conflicts[], _source, _date, _tag}` is drawn inside the Gold section: first in his view, after the mob farms in the All view, not at all in the other four views. `mining[]` and `herbalism[]` are `{skill, nodes, horde, best}`; `trainers` is one text, shown as a "Trainers" line; `sell[]` is `{rule, detail}` with `detail` behind a click; `conflicts[]` is `{topic, a, b}` behind a fold. `for` is the character letter it is written for, today `"P"`. A mob farm fits him with `fits[].who: "P"`, a `LOOT` row is his with `"P"` in its `for`, and `PROFS[].by_char.P` is accepted, though no shared profession board is drawn in his view today.

**State.** His level is `st.lvP`. Until one is saved the page uses `CHARS[4].level`, so keep that level right until the game sync has sent him once; after that the saved level wins and `CHARS[4].level` is only the fallback. His profession skills are `st.sk["P:mine"]` and `st.sk["P:herb"]` (outside `SKILL_KEYS`, which never changes). In a WF2 save code his level is the short field `p`, left out until a level is saved. The view name is `P` and the link is `#osric`.

**Game sync.** The PC1 watcher maps by name: a character whose name starts with "Osric" is sent as `P`. The server saves his level, his equipped gear and every profession the game reports for him; Mining and Herbalism are saved as `mine` and `herb`.

**The in-game War Table addon (paladin board since 2026-12-06).** The PC1 watcher builds his board from the same `osric` key, so what you write there also lands in the game:

- `osric.macros[]` become his board macros. `code` must fit 255 characters or the macro is left out. A number in `lvl` is the level it appears at; text in `lvl` gates nothing. `icon` is used as the game's own icon file name, which the sprite names are. The macro's name in the game is the first 16 characters of `title`, cut at " / ", " (" or a comma, so start each title with the words that tell it apart.
- `osric.trainer[]` becomes his trainer list ("Train now" and "Next trainer visit"). The addon checks every name against his spellbook, so write `spells` as exact spell names separated by commas. A trailing number is a rank ("Seal of Fury 3"). Put everything that is not a trainer spell in brackets or after a semicolon: brackets are dropped, a part whose bracket says "quest" is dropped whole, and so is everything after a semicolon and any part that starts with a small letter. A leading "Ranks:" is ignored.
- `dungeons.LOOT` rows with `"P"` in `for` are his drops in the dungeon list.
- Stat weights: since addon 1.14.2 his item tooltips have the upgrade line from built-in weights, RestedXP's Forever "Paladin - Protection" leveling rows by level bracket. `dungeons.STAT_WEIGHTS.P` `{stat: points}`, when you send it, replaces them whole, so send a full set and only with a cited Forever source. Stats the addon reads: `dps`, `str`, `agi`, `sta`, `int`, `spi`, `sp`, `heal`, `ap`, `crit`, `hit`, `mp5`, `hp5`, `armor`, and since 1.14.2 `def`, `dodge`, `parry`, `block`, `blockv` (block value).
- Bar layout (since 2026-12-06): the watcher gives him one from a plate built into the exporter (`OSRIC_PLATE` in `sync/wartable_export.py`), because the feed has none. It is made only of spells in `osric.trainer` and `osric.macros`, in the order of `osric.rotation`. Send `osric.plate` to replace it whole, F row included: `{"pool": [{"slot": 1, "spell": "Holy Strike", "lvl": 6}, ...], "fkeys": [{"k": "F1", "spell": "Righteous Fury (10)"}, ...]}`. `slot` 1 to 12 is Action Bar 1 (Naga 1 to 12; on the 6-button plate 7 to 12 are Shift + Naga 1 to 6), 13 to 18 is the 12-button plate's Shift layer, 19 to 24 are click-only buttons. `spell` is one exact spell name, `lvl` the level it is learned at, `until` the level it leaves the slot (two rows may share a slot: Purify until 42, Cleanse from 42). `fkeys` are F1 to F6, with the learn level in brackets after the name. Do not list macros on the plate: a button named after a spell becomes the `osric.macros` macro that casts that spell on its plain key, from that macro's `lvl` on. Shift + Naga 1 to 6 presses another button on both plates, so the `[mod:shift]` half of a macro never fires from those keys; use `[mod:ctrl]` for a second spell on a plate key (Ctrl + key presses the same button). Auras need no button: the game's stance bar has them. A plate with no usable `pool` row is ignored and the built-in one stays. The page does not draw this plate yet. Since feed v72 the built-in plate follows your `osric.plate_plan`: Holy Shield takes Naga 12 at 42 and Seal of Righteousness moves to a click button then, Voice of Truth has a click button from 20, Hammer of Wrath and Holy Wrath stay click-only, Hammer of the Righteous has no button. `plate_plan` is read by Claude, not by code: when it changes, say so in your DATA PUBLISHED block.
- `osric.spell_notes[]` (since feed v72): a row with `"kind": "seal-judgement"` takes its `name` off his trainer list in the addon, because what Judgement does under a seal is never in the spellbook and would read "Train now" for good. Keep that exact `kind` text and the exact spell name. Any other `kind` changes nothing in the addon. The page draws neither `spell_notes` nor `plate_plan`; what it shows of this advice is the `_note` rows in `osric.trainer`.

## Buffs and cooldowns to watch (page side added 2026-12-06)

`watch` is an optional top-level section (since feed v73). The page draws it as its own section, "Watch list" in the sticky bar, right under Rotations (in Osric's view right under his rotation), when at least one character has a row with a `name` and a known `type`. Without it the page shows nothing. The page reads it loosely: a missing part is skipped and a field it does not know is ignored. Nothing in it is ticked or saved, so there are no tick ids here.

What the page reads:

| Key | How it shows |
|---|---|
| `title` | Section heading. The caption is the page's own text; `captions.watch` replaces it. `lead` is not drawn (it explains the fields, not the game). |
| `C`, `V`, `K`, `D`, `P` | One board per character. His own view shows his board; the All view has a picker over the characters that have rows. |
| `<letter>.name`, `spec` | The board's title (with the level on the page) and the line under it. |
| `<letter>.level`, `level_source` | One small line at the bottom: the level you wrote the list at, and that the rows follow the page's level when the two differ. `null` reads "The feed has no confirmed level for him". `level_source` is the hover text of that line. |
| `<letter>.rows[]` `{name, type, action, why, note, from_level, until_level, icon, show}` | One row each, in your order, grouped by `type`. Visible: the icon, `name`, `action`. `why` and `note` sit behind "Why". |
| `<letter>.coming_later` | The text at the top of the "Coming later" fold. |
| `_tag`, `_source`, `_date` on `watch` | Tag, source and date under the board. |

- **Level.** Rows follow the level set on the page (the game sync writes it), never `watch.<letter>.level`. A row counts when `from_level` is at or below his level and his level is below `until_level`. Without `from_level` it counts from 1; without `until_level` it never ends. A row he has outgrown (`until_level` reached) is left out.
- **Rows above his level** sit greyed in the "Coming later (n)" fold, lowest level first, under the `coming_later` text, each with its level and type. The board itself shows only what he has.
- **Groups.** `buff` is "Buffs · keep up", `debuff` is "Debuffs · keep on the target", `proc` is "Procs · watch for" (left column); `cooldown` is "Cooldowns · press when it counts" (right column). A row with any other `type` is not drawn, and the checker rejects it.
- **`show`.** `"icon"` rows carry a "Tracker" mark and also make the "On a tracker bar" strip of icons at the top of the board (hover shows `name` and `action`). Any other value is a plain row.
- **Icons.** `icon` is used when the sprite has it. For Osric a missing one is guessed from the spell name. Otherwise the first two letters of `name` are shown. Not in the sprite as of v73: `inv_misc_horn_03` (Voice of Truth), `inv_misc_monsterfang_01` (Primal Bite), `spell_fire_incinerate` (Hellfire), `spell_nature_unyeildingstamina` (Leader of the Pack). `spell_holy_restoration` (Divine Protection) is drawn with the page's guess. Ask Claude for a missing one by its Wowhead icon name.
- **Addon (tracker bar, War Table 1.15.0).** The War Table addon draws every `show: "icon"` row as one icon on a bar in the game, for the character whose first name matches `<letter>.name` (`/war track` in the game lists what it follows). It reads `name`, `type`, `from_level`, `until_level`, `action` (the hover text), `icon` and the optional `track` object. Bright is up or ready, grey is missing or cooling down. Rows follow the character's real level in the game.
- **`track` on a row (optional): `{"how": ..., "names": [...], "ids": [...]}`.** It tells the addon what to look for in the game, because `name` is display text.
  - `how`: `"aura"` (a buff or proc on him, or his own debuff on the target), `"cooldown"` (a spell in his spellbook), `"pet"` (the pet that is out, by creature family), `"totem"` (a totem that is down), `"weapon"` (a temporary enchant on the main hand), `"item"` (an item in his bags, by a word in its name).
  - `names`: the exact in-game names, one or more. For an aura it is the name of the buff or debuff itself, not of the spell or talent that causes it (Clearcasting, not Omen of Clarity).
  - `ids`: spell ids of the aura itself, from Wowhead. Needed only for an aura no spellbook lists (a proc, a debuff left by a judgement or a talent): in a fight the game hides auras from addons and follows one by id only. Without ids the addon reads such an aura by name out of a fight and remembers its id the first time it sees it there.
  - Without `track` the addon guesses: a `cooldown` row is a spellbook cooldown and anything else an aura, with `"A / B"` read as two names and `"A (B)"` as A, then B. A built-in table covers the warlock pets, Healthstone, Soulstone, Windfury Weapon, the three totems in the v73 lists, Omen of Clarity (Clearcasting) and Searing Pain (Demonic Brand). A `track` object always wins over the guess.
  - A `cooldown` row whose spell is not in his spellbook is left off the bar (not trained, or a talent he did not take). An item's own cooldown is not drawn.
- **Daylight UI's Cooldown Manager (War Table 1.16.0).** `/war track daylight` in the game writes the same rows as a layout text that Jason pastes into the Cooldown Manager's Import box. A row becomes a piece only when it has a spell id (from his spellbook, from `track.ids`, or learned by the addon), so `track.ids` on procs and judgement debuffs matters here too. Pets become the one pet piece (warlock, hunter), a weapon row the main-hand piece, an item a piece only while one is in his bags.

## Consumables (page side added 2026-12-07)

Optional top-level key `consumables`. The page draws it as its own section, "Consumables" in the sticky bar, between Professions and Gold, in every view (Osric's too). One board per character; the All view has a picker. A missing or misshapen part is skipped, and unknown fields are ignored. Nothing in it is a tick id and nothing is saved.

| Key | Shape | Drawn as |
|---|---|---|
| `title` | text | the section heading |
| `rules` | list of `{name, text, tag}` | a closed fold on top, "Rules: how food, elixirs, potions and weapon buffs stack" |
| `C`, `V`, `K`, `D`, `P` | object per character | his board |
| `<letter>.name`, `.spec`, `.lead` | text | board title, the line under it, the paragraph under that |
| `<letter>.level`, `.level_source` | number or null, text | the line at the bottom ("The feed wrote this list with him at level N"); `level_source` is its hover text |
| `<letter>.rows[]` | `{name, type, action, why, how, note, from_level, until_level}` | one row each: `name` and `action` visible, `why`, `how` and `note` behind "Why / How" |
| `<letter>.top_picks[]` | `{slot, now[], next[]}` | only `slot` is read: which kinds get a box in the "Top picks" strip, in that order |
| `<letter>.coming_later` | text | first line of the "Coming later" fold, only while `level` equals the level on the page |
| `_tag`, `_source`, `_date` | text | under the board |

- **Levels.** Rows follow the level on the page (the game sync writes it), not `<letter>.level`. A row counts from `from_level` up to **and including** `until_level`. This differs from `watch`, where `until_level` is the first level a row no longer counts. A row with no `until_level` never ends. A row past `until_level` is left out; a row above his level sits greyed in the "Coming later" fold, by level.
- **No level anywhere.** Only when `level` is null and the page still has him at 1 does the board list every row by `from_level` with no split.
- **Kinds.** Rows are grouped by `type` in this order: food, drink, health potion, mana potion, combat potion, elixir, flask, weapon oil, weapon stone, healthstone, soulstone, armor kit, scroll, bandage, profession. Any other `type` (rune) is drawn after those, by name. `type` is matched in lower case.
- **Top picks.** The strip is worked out from the rows at the level on the page: "now" is every row of that kind he can use, "Next" the next four above his level with their level. So `now` and `next` in `top_picks` are not shown as sent; at the level the feed wrote them they come out the same. With no `top_picks` the strip uses food, drink, health potion, mana potion, elixir, flask, weapon oil, weapon stone, healthstone, armor kit and bandage.
- **`how`.** " | " between two ways to get an item makes two lines.
- **Not drawn:** `consumables.lead` and `consumables._note` (they describe the fields), `key`, `show`. The caption is `captions.consumables` (set since feed v80); without it the page uses its own.
- **Checker.** No rule for this key yet. The page reads it defensively, so a bad part is skipped, not fatal.
