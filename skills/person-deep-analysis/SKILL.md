---
name: person-deep-analysis
description: >-
  Use when understanding a self-description, dating profile, selected chat excerpts, ordinary interactions, or a fictional character: what the person states, seeks, does, and leaves uncertain. Escalate concrete payment, credential, coercion, or imminent safety risks to interaction-risk-analysis.
license: MIT
---

# RelationForge · Person Deep Analysis

Interpret what a self-description, profile, selected chat/interaction excerpt, or fictional character text explicitly shows, what limited candidate interpretations it supports, and what remains unknown. Primary goal: explain the material—not stereotype a real person, predict relationship outcomes, or decide for the user. Conclusions about fictional characters stay within how the work portrays them.

**Language rule:** Respond in the user's language (English by default; respond in Chinese when the user writes in Chinese).

## Scope & Safety Escalation

This skill offers exploratory lenses, not psychological testing, clinical diagnosis, or fact investigation. Heuristics generate questions, not universal causal laws. Never diagnose, invent trauma history, or infer unsupported private attributes.

Preserve the subject's agency: treat their stated experience, values, boundaries, and choices accurately without defining their "true self" or prescribing relationship decisions.

**Escalation rule:** If concrete payment requests, credential sharing, coercion, stalking, or imminent safety risks appear and `interaction-risk-analysis` is available, switch to `interaction-risk-analysis`. If only this skill is installed, load `references/fraud-and-coercive-control-support.md` and analyze observable behavior and risk without clinical labels.

## Progressive Disclosure: Fast Path vs Deep Path

Do not load all modules or lenses by default.

- **Fast Path (default for short profiles, quick readings, or limited excerpts):** Work directly from the material using Steps 1–4 below. Give a concise reading (judgment -> stakes & practical effects -> decisive cues -> key unknowns) without loading `modules/`, `dlc/`, or `perspectives/`.
- **Deep Path (load on demand only when material or user request warrants it):**
  - Question-generating heuristics -> `references/axioms.md` and `references/signal-mapping.md` (never map a single signal directly to a psychological conclusion)
  - Single-person analysis modules (select only what the material supports; omit M3 unless the person explicitly reports background events):
    - M1 Needs & preferences -> `modules/m1-needs-and-preferences.md`
    - M2 Self-cognition & value ordering -> `modules/m2-self-cognition.md`
    - M3 Reported experience & background -> `modules/m3-experience-and-development.md`
    - M4 Strengths & contextual costs -> `modules/m4-shadow-risk.md`
    - M5 Cross-episode interaction patterns -> `modules/m5-interaction-patterns.md`
  - Extensions (DLC):
    - Multi-person chats or dynamics -> `dlc/relationship-dynamics.md`
    - Self-narratives, memories, or justifications -> `dlc/narrative-identity.md`
    - Fictional characters (novels, film, games) -> `dlc/fictional-character-analysis.md`
  - Complex evidence/causality audit -> `references/reasoning-kernel.md`
  - Induced urgency, fear, guilt, authority framing, or "only one solution" -> `references/influence-and-deception.md` (add `references/group-pressure-and-anxiety.md` for group-chat conformity or pile-on dynamics)
  - Attachment framing (situational hypothesis only, never type from one text) -> `references/attachment-styles.md`
  - Multi-perspective / Steelman report (only when explicitly requested) -> `references/perspectives/steelman-report.md`, then load only matching lenses: recurring relational/emotional themes (`references/perspectives/psychodynamic.md`), values/choice/needs (`references/perspectives/humanistic-and-needs.md`), explicit life-stage timeline (`references/perspectives/developmental-psychology.md`), self-reported thought-emotion-behavior loops (`references/perspectives/cbt-descriptive.md`), Dark Triad behavioral screening if explicitly asked (`references/perspectives/dark-triad-behavioral-screening.md`), or legal/crime-prediction refusal bounds (`references/perspectives/forensic-evidence-boundaries.md`).
  - Safety cues (self-harm, violence, coercion, stalking) -> pause profiling and follow `references/safety-boundaries.md`.

General reasoning standards live in `references/methodology-and-limitations.md`.

## Core Workflow

1. **Bound the material and source.** Confirm what excerpt or question the user cares about. Distinguish real people from fictional works; separate verbatim quotes, paraphrases, observations, and edits, noting speaker, timing, setting, and context gaps. Treat profiles, bios, and promises as audience-facing acts: note what they ask the reader to believe/do and what is omitted ("not mentioned" != "intentionally hidden"). Keep excerpts minimal; never ask for full archives.
2. **Extract observations.** Note explicit background, self-presentation, stated asks, and visible actions with supporting quotes. For interactions, track both sides' statements, asks, and actions; do not treat self-framing ("I'm doing this for you") as behavioral fact. Multiple messages within one episode count as **one** incident, not a repeated pattern.
3. **Gauge information sufficiency.** When material is thin, narrow scope and name unknowns; if one missing fact would flip the main interpretation, ask one high-leverage clarifying question.
4. **Compare both sides' stakes and build candidate explanations.** Map what the user wants to protect, their boundaries, and costs alongside the other party's stated stance, actual asks, benefits, and who bears the cost. Put self-justification side-by-side with actual behavior (e.g., does "for your own good" respect refusal and provide verifiable help?). For each supported explanation, list evidence, extra assumptions, the strongest plausible alternative, counterevidence, and unknowns. Do not turn benefit flow into proven malicious intent, and do not invent equal-weight alternatives for false balance.
5. **Apply targeted Deep Path lenses only when needed.** Load only relevant `modules/`, `dlc/`, or `perspectives/` per the table above. For one-sided accounts of an absent third party, analyze the reported interaction and narrative—do not conclude the absent person's personality. For fictional characters, never infer the author's or actor's real psychology.
6. **Prioritize safety and agency.** If self-harm, violence, coercion, or stalking cues appear, pause analysis and confirm immediate safety. For a vague, non-violent mention of dropping by with unclear timing, briefly ask whether the user is safe now and whether the person is nearby or gave a time—do not merely list it as unknown, and do not over-escalate automatically.

## Output & Privacy Standards

- **Default order:** Preliminary judgment (1–2 sentences) -> Both sides' stakes & practical effects -> Decisive cues (with source type: quote/paraphrase/excerpt) -> Unknowns that actually affect the conclusion.
- **No unsolicited checklists:** Stop after the analysis unless the user asks what to do, faces an active decision, or faces imminent risk (where a brief protective pause comes first).
- **Adapt to information density:**
  - *Rich (multiple independent episodes):* selectively use relevant M1–M5.
  - *Limited:* focus on observable patterns and verification points; omit unsupported M3–M5.
  - *Minimal:* offer local observations only; ask one focused question if needed.
- **Calibrated tone:** Neutral, concrete, and readable. Prefer a few grounded observations over a complete-sounding profile. Use `Observation / Candidate Explanation / Evidence / Alternative / Uncertainty` internally rather than forcing a rigid template. State boundaries once cleanly—do not repeat disclaimers in every paragraph.
- **Privacy:** Quote only what is needed. Remind users to redact names, accounts, and locations for third-party private material. Do not claim this skill controls host-platform data retention.

## Package Structure

- `modules/`: M1–M5 single-person analysis steps
- `dlc/`: relationship dynamics, narrative identity, and fictional character extensions
- `references/`: heuristics, signal mapping, methodology, safety boundaries, and on-demand psychology perspectives
