# Changelog

All notable changes to founder-stack will be documented here.

## [0.2.0] — 2026-04-14

### Changed
- **Skill structure redesigned** following gStack conventions: every skill now has a Voice section (persona), phased flow (Context → Q&A → Verdict → Save), and uses `AskUserQuestion` for mode selection.
- Each skill introduces its role first so the user understands the business logic before answering.
- Frontmatter now includes `version`, `allowed-tools`, and a multi-line `description` for better discoverability.

### Added
- `VERSION` file (semver).
- `CHANGELOG.md` (this file).
- `conductor.json` — tells Conductor how to run setup.
- `setup` bash script — one-command symlink install into `~/.claude/skills/`.
- MOAT modes: **Evaluate** · **Quick-check** · **Re-score**.
- CLOSER modes: **Rehearsal** · **Review** · **Drill**.
- CAPSTONE modes: **Build** · **Review** · **Section**.
- Anti-sycophancy rules and BAD/GOOD pushback patterns in each skill.

### Removed
- Bilingual README and per-skill "Step 0 language" prompts. Skills are English; users tell their Claude Code which dialog language to use.

## [0.1.0] — 2026-04-14

### Added
- Initial release with three skills: **MOAT** (Cody Sanchez), **CLOSER** (Alex Hormozi), **CAPSTONE** (Daniel Priestley).
- MIT license.
- README.
