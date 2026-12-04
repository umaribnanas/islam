# Quran Study Repository — Workspace Rules

Follow these conventions automatically whenever creating, editing, or cross-linking files in this repository.

---

## 1. Directory & File-Naming Conventions

- **Surah Notes:** `surahs/juz-XX/XXX-surah-name.md`
  - `juz-XX`: Zero-padded Juz folder (`juz-01` through `juz-30`) corresponding to the Juz where the Surah **begins**. (If a Surah spans multiple Juz, place the file in its starting Juz folder and list every Juz it spans in the `juz` YAML array, e.g., `juz: [1, 2, 3]` for Al-Baqarah.)
  - `XXX`: 3-digit zero-padded Surah number (`001` through `114`).
  - `surah-name`: Lowercase ASCII kebab-case transliteration without apostrophes or diacritics (e.g., `001-al-fatihah.md`, `003-ali-imran.md`, `067-al-mulk.md`, `080-abasa.md`, `114-an-nas.md`).
- **Themes:** `themes/<topic-slug>.md` (lowercase kebab-case, e.g., `patience-sabr.md`, `justice-adl.md`, `wealth-and-charity.md`).
- **Stories:** `stories/<story-slug>.md` (lowercase kebab-case, e.g., `prophet-musa.md`, `people-of-the-cave.md`).
- **Rules:** `rules/<rule-slug>.md` (lowercase kebab-case, e.g., `sincerity-in-charity.md`, `speaking-kindly.md`).
- **Vocabulary:** `vocabulary/key-arabic-terms.md` (single shared tracker table sorted alphabetically by transliteration).
- **Progress Tracker:** `progress/READING_TRACKER.md` (table of all 114 Surahs).
- **Templates:** Files prefixed with `_` (`_SURAH_TEMPLATE.md`, `_THEME_TEMPLATE.md`, `_STORY_TEMPLATE.md`, `_RULE_TEMPLATE.md`) must never be overwritten with individual study notes—always copy their exact structure into new files.

---

## 2. YAML Frontmatter Schemas

### Surah Files (`surahs/juz-XX/XXX-surah-name.md`)
Must include all of these exact keys:
```yaml
---
surah_number: 67
name_arabic: "سورة الملك"
name_english: "The Sovereignty"
revelation_type: Meccan # Meccan | Medinan
juz: [29]
verse_count: 30
status: not_started # not_started | in_progress | completed
tags: []
---
```

### Theme Files (`themes/<topic-slug>.md`)
```yaml
---
theme: ""
arabic_term: ""
root: ""
status: draft # draft | active | comprehensive
tags: []
---
```

### Story Files (`stories/<story-slug>.md`)
```yaml
---
story: ""
figure_or_community: ""
story_type: prophetic # prophetic | historical | parable
surahs_mentioned: []
status: draft # draft | active | complete
tags: []
---
```

### Rule Files (`rules/<rule-slug>.md`)
```yaml
---
rule: ""
category: ethics # ethics | worship | social-conduct | prohibitions
ruling_type: command # command | encouragement | prohibition | principle
status: draft # draft | active | reviewed
tags: []
---
```

---

## 3. Required Template Sections

Every new Surah note must preserve the exact top-level sections from `surahs/_SURAH_TEMPLATE.md` in order:
1. `## Core Theme`
2. `## Verse Section Map` (including `### Detailed Notes by Section`)
3. `## Stories & Parables`
4. `## Rules (Do's & Don'ts)` (with `### Do's` and `### Don'ts`)
5. `## Key Vocabulary`
6. `## Cross-References`
7. `## Personal Reflections`

Use `surahs/juz-29/067-al-mulk.md` as the quality and formatting reference.

---

## 4. Linking, Accuracy & Maintenance Rules

- **Relative Markdown Links Only:** Always use standard relative Markdown links (e.g., `[067 — Al-Mulk](../surahs/juz-29/067-al-mulk.md)`), never Obsidian-only `[[wikilinks]]`, so links work in VS Code, Obsidian, and GitHub web preview.
- **No Broken Links:** Only link to files that actually exist in the repository. If referencing a Surah note not yet created, write the planned filename in backticks marked `*(planned, juz-XX)*` instead of creating a dead Markdown link.
- **Keep Trackers in Sync:**
  - When creating or completing a Surah note, update its row in `progress/READING_TRACKER.md` (link the Surah name to its file path, update status `☐ Not Started` / `◐ In Progress` / `☑ Completed`, set `Date Completed`, and update the summary counters).
  - When adding notable roots/terms in a Surah's `## Key Vocabulary` table, also add or cross-link them in `vocabulary/key-arabic-terms.md`.
- **Citation & Content Discipline:**
  - Always cite exact `Surah:Verse` numbers (e.g., `67:15`).
  - Keep Quranic content/summaries grounded and distinct from personal takeaways under `## Personal Reflections`.
  - When cross-linking into existing notes, preserve the user's personal reflections and existing edits.
