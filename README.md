[Chinese](README.zh-CN.md)

# RelationForge

*Evidence-first reasoning for people, interactions, and risk*

Separate facts, behavior, and risk without labeling people.

RelationForge contains two independently installable Agent Skills that help you separate the material at hand, possible explanations, and unknowns while keeping verification and decisions with you.

When a conversation feels off but you cannot explain why, or you want to understand a profile without asking AI to label the person, bring in the relevant excerpts. The Skills help show what the material supports, what else could explain it, and what remains unknown.

| Skill | When to use it | What it does | Use instead |
|---|---|---|---|
| `interaction-risk-analysis` | You suspect a scam, manipulation, coercion, abuse, or bullying and need to understand an interaction and immediate risks | Builds an event timeline, examines observable effects and repeated patterns, and compares evidence-based explanations; verification and response options are offered when relevant | For a self-description, profile, or interaction with no concrete risk cue, use `person-deep-analysis` |
| `person-deep-analysis` | You want to understand a self-description, profile, selected chat or interaction excerpts, or a fictional character; you may explicitly request multiple perspectives | Separates quotes and observable behavior from limited interpretations, drawing on relevant person, relationship, narrative, or psychological lenses | For concrete payment, credential, coercion, or imminent safety risks, use `interaction-risk-analysis` |

Each skill's description names the other skill when a task crosses that boundary. Both can address concerning relationship interactions. If someone is pressuring you for money or credentials, threatening you, or controlling your choices, address immediate financial and personal safety first. Neither Skill diagnoses a person, establishes a crime or hidden motive, or decides a relationship for you.

By default, the Skills explain the person or interaction rather than append a checklist of advice. They follow a progressive-disclosure design (a lightweight Fast Path for short excerpts, loading `references/`, `modules/`, `dlc/`, and optional psychology lenses only on demand) and respond in the user's language (English by default; Chinese when you write in Chinese). They discuss options when you ask what to do or face an important decision; imminent payment, credential, or physical danger calls for a brief protective warning first. Missing details alone do not prove intentional concealment, and subjective motives are not assigned precise probabilities without reliable reference data.

[Synthetic scenario demos](docs/demos/README.md) · [Acceptance cases](evals/interaction-risk-cases.json) · [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) · [MIT License](LICENSE)

## See an example

**Synthetic exchange:** “Transfer the money to this platform tonight. Don’t tell your friends. This chance won’t come again; if you trusted me, you’d do it.”

`interaction-risk-analysis` would first identify what is directly present: urgent payment pressure, a request for secrecy, discouraging outside verification, and tying payment to affection. It can explain how those actions limit independent judgment while making clear that this excerpt alone cannot verify the person’s identity or establish their motive. You could pause the transfer and verify the platform and recipient through official channels you find independently.

**You can protect your money before you know the other person’s motive.** [More synthetic scenarios](docs/demos/README.md)

## Choose and try a Skill

For a romance-investment offer where someone blocks company verification and demands payment tonight, use `interaction-risk-analysis`. It can lay out the timeline, separate identity claims from verified facts, explain how secrecy and urgency affect your options, and identify what to verify independently.

For a self-description, profile, selected messages, or character in a story, use `person-deep-analysis`. It identifies what the material supports, offers limited alternative interpretations, and names what remains unknown. Fictional-character conclusions stay within the work; a multi-perspective report is used only when explicitly requested.

You can ask in ordinary language or invoke either Skill explicitly:

```text
$interaction-risk-analysis
Build a timeline of this interaction. Separate quotes, claims, observed behavior, and inference; explain practical effects, plausible interpretations, counterevidence, and unknowns, then offer independently verifiable options.
```

```text
$person-deep-analysis
Separate what this material explicitly shows from possible interpretations. Give supporting evidence, reasonable alternatives, and unknowns; do not infer a real person’s stable personality from a short excerpt.
```

## Install

Repository: <https://github.com/Liyuk/relation-forge>. Choose either Skill or install both separately.

| Skill | Codex | Claude Code |
|---|---|---|
| Interaction Risk Analysis | `npx skills add Liyuk/relation-forge --skill interaction-risk-analysis -g -a codex -y` | `npx skills add Liyuk/relation-forge --skill interaction-risk-analysis -g -a claude-code -y` |
| Person Deep Analysis | `npx skills add Liyuk/relation-forge --skill person-deep-analysis -g -a codex -y` | `npx skills add Liyuk/relation-forge --skill person-deep-analysis -g -a claude-code -y` |

## Shared limits

These Skills provide repeatable analysis methods, not automatic detection, psychological testing, clinical diagnosis, legal findings, investigation, bank fraud control, or fund recovery. Limited text cannot establish a complete personality, criminal conduct, or subjective intent. Psychological lenses are prompts for questions and limited interpretations. For urgent safety, account, or payment risks, take practical protective steps and verify through official channels you find yourself. Share only the excerpts needed for your question; remove unnecessary names, account details, contact information, and full private chats. Data handling depends on the host platform.

The same two skills are also published in [Liyuk/skills](https://github.com/Liyuk/skills). That catalog pins an earlier snapshot of this repository, so the copies can differ. `person-deep-analysis` and `interaction-risk-analysis` in that repository overlap this one; other skills there cover engineering decisions, leadership, and everyday communication, and are not substitutes for these two.

## Scenarios and checks

The [synthetic scenario demos](docs/demos/README.md) illustrate event analysis, alternative explanations, evidence updates, and safety options; they do not establish real-world accuracy. Contributors can check the repository's acceptance cases and behavior boundaries with:

```sh
python3 scripts/validate_skill.py
python3 scripts/sync_shared_copies.py --check
python3 -m unittest discover -s tests -v
python3 scripts/validate_evals.py
python3 scripts/validate_safety_evals.py
python3 scripts/validate_interaction_risk_evals.py
python3 scripts/check_skill_discovery.py
python3 scripts/check_skill_installation.py
```

License: MIT.
