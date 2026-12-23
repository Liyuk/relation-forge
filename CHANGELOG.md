# Changelog

All notable changes to RelationForge are documented in this file.

## 1.0.0 (2026-12-22)

- **English-first entrypoints with automatic language matching:** Standardized `SKILL.md` prompts, frontmatter descriptions, and `agents/openai.yaml` metadata in English across both `interaction-risk-analysis` and `person-deep-analysis`, with an explicit rule to respond in Chinese whenever the user writes in Chinese.
- **Progressive disclosure (Fast Path vs Deep Path):** Restructured both skills so short excerpts and routine checks stay lightweight by default, loading `references/`, `modules/`, `dlc/`, and optional psychology lenses only when triggered.
- **Validation & CI hardening:** Fixed `scripts/validate_skill.py` symlinked-root path resolution on macOS (`/var` -> `/private/var`), upgraded GitHub Actions workflow steps, and tightened `.gitignore` for local scratch directories.
- **Shared copies & handoffs:** Preserved self-contained skill packages via `shared/manifest.json` and explicit cross-skill handoff boundaries between `interaction-risk-analysis` and `person-deep-analysis`.
