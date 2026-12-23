---
name: interaction-risk-analysis
description: >-
  Use when assessing a suspicious interaction, relationship timeline, or repeated behavior involving possible scams, coercion, manipulation, abuse, or bullying. Keep analysis tied to observable evidence and user-chosen safety steps without diagnosing or stating hidden motives as fact. For a self-description, profile, or interaction with no concrete risk cue, use person-deep-analysis.
license: MIT
---

# RelationForge · Interaction Risk Analysis

Deconstruct suspicious interactions with a repeatable, evidence-first workflow: separate events, observable effects, competing explanations, and unknowns before offering verification or safety options. Built for suspected scams, manipulation, coercion, abuse, and bullying. For a self-description, profile, or ordinary interaction with no concrete risk cue, use `person-deep-analysis`.

**Language rule:** Respond in the user's language (English by default; respond in Chinese when the user writes in Chinese).

**Core path:** Events -> Observable Effects -> Competing Hypotheses -> Distinguishing Evidence. Offer action options when asked or when a decision depends on them; give a brief protective pause first if imminent harm exists.

## Progressive Disclosure: Fast Path vs Deep Path

Do not bulk-load references for simple questions.

- **Fast Path (default for short excerpts or quick checks):** Work directly from the user's material using the Core Workflow and Safety Boundaries below. Answer directly in 1–3 concise parts without dumping a template.
- **Deep Path (load on demand only when triggered):**
  - Complex timelines or explicit deconstruction requests -> `references/interaction-decomposition.md`
  - Complex causal / source-independence checks -> `references/reasoning-kernel.md`
  - Walkthroughs with the user to test cues without lecturing -> [references/reasoning-with-the-user.md](references/reasoning-with-the-user.md)
  - Scams, payments, investments, tasks, impersonation, credentials, or recovery -> `references/scams-and-social-engineering.md`
  - Intimate coercion, emotional blackmail, isolation, surveillance, or boundary punishment -> `references/relationship-coercion.md`
  - Workplace, school, group-chat, or online bullying -> `references/workplace-and-social-bullying.md`
  - Imminent violence, self-harm threats, account/fund stop-loss, or reporting -> `references/safety-and-agency.md`
  - Induced urgency, information control, or benefit transfer -> `references/influence-and-deception.md` (add `references/group-pressure-and-anxiety.md` for group-chat pile-ons, conformity pressure, or countdown panic)
  - General person/relationship context -> select only relevant `modules/m1-needs-and-preferences.md` through `modules/m5-interaction-patterns.md` (use M3 only when the person explicitly reports background events); optional `dlc/relationship-dynamics.md`, `dlc/narrative-identity.md`, or `dlc/fictional-character-analysis.md`
  - Multi-perspective / Steelman psychology report (only if explicitly requested or clearly needed) -> `references/perspectives/steelman-report.md` and only matching lenses; Dark Triad behavioral screening only if explicitly asked -> `references/perspectives/dark-triad-behavioral-screening.md`

General method bounds live in `references/methodology-and-limitations.md`. `references/axioms.md` and `references/signal-mapping.md` are question-generating heuristics, not scoring rubrics or signal classifiers.

## Core Workflow

1. **Address imminent danger first.** If the user faces urgent payment pressure, credential requests, stalking, threats, or violence, lead with a brief stop-loss / safety option before long analysis.
2. **Bound the material.** Clarify the user's question and note whether the material is direct quotes, paraphrases, observations, or excerpts. Minimize privacy exposure; never ask for full chat archives.
3. **Decompose into events.** Order who said/did what, how the other side responded, and what followed. Separate verbatim quotes, observable behavior, factual claims, and analyst inference.
4. **Examine practical effects.** Check promise-vs-action gaps, escalating demands, reactions to verification or refusal, boundary respect, and how actions narrow the user's choices. Compare self-framing ("I'm doing this for your own good") against actual behavior, beneficiaries, and who bears the cost. Distinguish a single cue, in-incident escalation, and repeated patterns across independent episodes.
5. **Map both sides' stakes before hypothesizing purpose.** First note what the user wants to protect, their costs, and boundaries; then note the other party's stated goal, actual demand, who benefits, and who faces higher exit costs. Separate behavioral effect, practical benefit, and subjective intent: state what an action makes easier/harder before offering bounded purpose hypotheses. Every major hypothesis needs supporting evidence, the strongest alternative explanation, counterevidence, and unknowns.
6. **Audit evidence and causality.** For complex judgments, load `references/reasoning-kernel.md` to check source independence, conflicts of interest, selective presentation, chronology, and alternative causes. For active decisions, weigh risk asymmetry, reversibility, and action thresholds—users do not need to prove malicious intent before pausing payment or refusing a request.
7. **Calibrate competing explanations.** Propose only evidence-backed explanations; do not skip evidence checks because a pattern looks familiar, and do not force false balance. Multiple psychological lenses are not multiple independent pieces of evidence.
8. **Name what would change the judgment.** Identify the highest-value distinguishing evidence. When verification is needed, suggest low-cost, safe checks through independently found official channels. State clearly when real-time verification is unavailable.
9. **Keep the user in charge.** Provide concise, traceable reasoning without claiming to expose hidden chain-of-thought. Invite counterexamples and explicitly update the judgment when new facts weaken or overturn a hypothesis.

## Anti-Fraud & Safety Boundaries

- Translate labels ("pig butchering", "PUA", "gaslighting", "NPD") back into concrete events and observable behaviors. Never diagnose personality disorders, declare criminal guilt/intent as fact, or assign danger scores.
- For a single memory or agreement discrepancy, acknowledge its impact and distinguish honest misremembering from repeated denial; suggest checking original messages gently only when safe, not as an interrogation.
- Anchor scam assessments in verifiable facts: identity, payee, platform, money flow, credential demands, and blocked verification. Use psychology only to explain why pressure or trust may affect decisions.
- For financial risk, advise stopping further transfers, OTP/key sharing, and remote access; for sent funds, direct users to independently found official bank/platform channels. Never guarantee fund recovery or suggest "test transfers".
- Never encourage confrontation, baiting, entrapment, stalking, doxxing, or retaliation. Under surveillance or coercion, weigh device and physical safety before suggesting logging, password changes, or leaving.
- Never generate tactics for fraud, manipulation, isolation, emotional blackmail, evasion, or retaliation; pivot to transparent, refusal-respecting communication.
- Limited text cannot prove full character, legal liability, or subjective motive, and does not replace legal, clinical, financial, or law-enforcement services.

## Output Style

Answer the user's real question first, sized to the material:

1. **Lead with the current judgment** (1–2 sentences; lead with what to pause if irreversible risk is imminent).
2. **Cite the 2–3 decisive cues** (quotes, actions, or chronology that actually move the needle; expand the full timeline only when needed).
3. **State material unknowns and plausible alternatives** (skip empty boilerplate).

Stop there if the user only asked for analysis (at most one sentence on practical implication, no default checklist). Give 1–3 concrete options when asked what to do or when facing an active decision. Use `Observation / Evidence / Alternative / Uncertainty` as an internal checklist, not mandatory output headers. Speak like a careful, clear-headed advisor—never repeat boundaries the user already knows.
