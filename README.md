# Quran Study Repository

A structured, personal knowledge base for studying, summarizing, and cross-referencing the entire Quran—covering Surah breakdowns, thematic concepts, prophetic narratives, practical rulings, and Arabic root vocabulary.

Designed to work cleanly in **VS Code**, **Obsidian**, and **GitHub** using standard Markdown, YAML frontmatter, and relative links.

---

## Repository Structure

```text
.
├── .antigravity/
│   └── rules.md                 # Authoritative naming, frontmatter, and template rules
├── AGENTS.md                    # Root workspace rule entrypoint for Antigravity
├── progress/
│   └── READING_TRACKER.md       # Checklist of all 114 Surahs (6,236 verses)
├── rules/
│   └── _RULE_TEMPLATE.md        # Template for ethics, worship, social conduct & prohibitions
├── stories/
│   └── _STORY_TEMPLATE.md       # Template for mapping Prophetic stories across Surahs
├── surahs/
│   ├── _SURAH_TEMPLATE.md       # Standardized Surah study template
│   ├── juz-01/ ... juz-30/      # Surah notes organized by Juz (1–30)
│   └── juz-29/
│       └── 067-al-mulk.md       # Complete starter example
├── themes/
│   ├── _THEME_TEMPLATE.md       # Template for recurring Quranic concepts
│   ├── justice-adl.md           # Starter theme: Justice & Equity
│   ├── patience-sabr.md         # Starter theme: Patience & Steadfastness
│   └── wealth-and-charity.md    # Starter theme: Wealth, Provision & Charity
├── vocabulary/
│   └── key-arabic-terms.md      # High-frequency Quranic roots, meanings & verse links
├── LICENSE
└── README.md
```

---

## Daily Study Workflow

1. **Pick Your Surah:** Open [`READING_TRACKER.md`](progress/READING_TRACKER.md), select a Surah, and mark it `◐ In Progress` (with `status: in_progress` in its frontmatter).
2. **Create the Note:** Copy [`_SURAH_TEMPLATE.md`](surahs/_SURAH_TEMPLATE.md) into the Juz folder where the Surah *begins* (e.g., `surahs/juz-01/001-al-fatihah.md`). Use [`067-al-mulk.md`](surahs/juz-29/067-al-mulk.md) as a reference.
3. **Read in Chunked Sections:** Study 3–8 verses at a time with translation and trusted *tafsir*. Fill in the **Verse Section Map** and **Detailed Notes by Section**.
4. **Extract & Cross-Link:**
   - Add recurring concepts to [`themes/`](themes/_THEME_TEMPLATE.md).
   - Map multi-Surah narratives in [`stories/`](stories/_STORY_TEMPLATE.md).
   - Capture actionable commands/prohibitions in [`rules/`](rules/_RULE_TEMPLATE.md).
   - Log important Arabic roots in [`key-arabic-terms.md`](vocabulary/key-arabic-terms.md).
5. **Reflect & Complete:** Write your **Personal Reflections** (one actionable takeaway + open questions), set `status: completed` in YAML frontmatter, and update [`READING_TRACKER.md`](progress/READING_TRACKER.md) with `☑ Completed` and the completion date.

---

## Naming & Formatting Conventions

- **Surah files:** `XXX-surah-name.md` (zero-padded 3-digit Surah number, lowercase ASCII kebab-case), placed inside `surahs/juz-XX/` matching the Juz where the Surah starts.
  - Examples: `001-al-fatihah.md`, `002-al-baqarah.md`, `067-al-mulk.md`, `114-an-nas.md`.
- **Theme, Story & Rule files:** Lowercase kebab-case descriptive slugs (e.g., `patience-sabr.md`, `prophet-yusuf.md`, `honoring-parents.md`).
- **Links:** Always use **standard relative Markdown links** (e.g., `` `[067 — Al-Mulk](../surahs/juz-29/067-al-mulk.md)` `` from `themes/`, or `` `[Patience](../../themes/patience-sabr.md)` `` from `surahs/juz-XX/`) so navigation works seamlessly in VS Code, Obsidian, and GitHub web preview.
- **Templates:** Any file prefixed with `_` (such as `_SURAH_TEMPLATE.md`) is a structural template—do not edit it for study notes; copy it instead.

---

## Quick Start: Adding a New Entry

### Add a New Surah Manually
1. Check the Surah number, verse count, and starting Juz in [`READING_TRACKER.md`](progress/READING_TRACKER.md).
2. Copy [`surahs/_SURAH_TEMPLATE.md`](surahs/_SURAH_TEMPLATE.md) to `surahs/juz-XX/XXX-surah-name.md`.
3. Fill out the YAML frontmatter (`surah_number`, `name_arabic`, `name_english`, `revelation_type`, `juz`, `verse_count`, `status`, `tags`) and the study sections.

### Add a New Theme Manually
1. Copy [`themes/_THEME_TEMPLATE.md`](themes/_THEME_TEMPLATE.md) to `themes/<concept-slug>.md`.
2. Add the Arabic term, root (`x-y-z`), framing, and a **Verse Index** linking back to studied Surah files.

### Using Antigravity in Future Sessions
Workspace rules are configured in [`.antigravity/rules.md`](.antigravity/rules.md) (and loaded via [`AGENTS.md`](AGENTS.md)). In future sessions, you can simply ask:
- *"Create a draft template for Surah Al-Kahf"*
- *"Cross-link verses about gratitude from Surah Al-Mulk to a new theme"*
- *"Add these Arabic roots from Surah Luqman to the vocabulary tracker"*
