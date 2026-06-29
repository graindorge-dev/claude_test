# Academic Research Skills Changelog

Cross-skill fixes and update history.

---

## 2026-04-09

### Information Systems — Basket of 8 → Senior Scholars' Basket of 11 (v3.1.1)

External contribution from [@cloudenochcsis](https://github.com/cloudenochcsis) via [PR #8](https://github.com/Imbad0202/academic-research-skills/pull/8).

**Files changed**: 1 file, +20 / −2 lines

**`academic-paper-reviewer/references/top_journals_by_field.md`**
- Section 7 heading: "Information Systems (Basket of 8)" → "Information Systems (Senior Scholars' Basket of 11)"
- Added 3 journals to complete the AIS official list:
  - *Decision Support Systems* (Elsevier, IF 6-8) — Analytics, decision-making, DSS design and evaluation
  - *Information & Management* (Elsevier, IF 8-11) — IS management, technology adoption, organizational impact
  - *Information and Organization* (Elsevier, IF 5-7) — Socio-material perspectives, qualitative and interpretive research
- Subsequent sections renumbered: Interdisciplinary → 8, Asian & Regional → 9

**Why Basket of 11 instead of Basket of 8**: The "Basket of 8" is a widely-cited shorthand, but the [AIS College of Senior Scholars](https://aisnet.org/research/seniorscholarsbasket/) officially recognizes 11 premier journals. Most IS doctoral programs and tenure committees reference the full Basket of 11. AIS is the authoritative IS academic organization (equivalent to ACM for computer science or APA for psychology).

**Verification**: All 11 journals cross-checked against the AIS official page. cloudenochcsis's diff matched 1:1 against the source list and used the same metadata format established by the v2.9 Basket of 8 entries.

---

## 2026-04-06

### Anti-Context-Rot + Cognitive Frameworks + Lean Size (v3.1)

Inspired by patterns from [aspi6246/Claude-Code-Skills-for-Academics](https://github.com/aspi6246/Claude-Code-Skills-for-Academics).

**Files changed**: 28 files, +1,180 / −105 lines

**`deep-research/SKILL.md`** (−84 lines, now 583 lines)
- Removed 3 redundant sections:
  - § "Why This System Works" (motivational, already covered in agent prompts)
  - § "Common Anti-Patterns" (repeated in multiple agent files)
  - § "Integration Notes" (one-liner already in Routing Rules)
- These sections added value in v1.0 when agents were shorter; after v2.x agent expansions, they became echo chambers.

**`deep-research/agents/`** (new: cognitive_scaffolding_agent.md, updated: 4 agents)
- New `cognitive_scaffolding_agent.md`: Metacognitive layer that maps researcher's epistemic state, tracks knowledge gaps, and identifies when more sources vs. synthesis is needed. Inspired by distributed cognition theory (Hutchins 1995) and productive failure research (Kapur 2016).
- Updated `literature_search_agent.md`: Added 3 new database protocols (PsycINFO, JSTOR, Google Scholar verification), temporal scope enforcement (reject sources >10 years old for fast-moving fields unless foundational).
- Updated `synthesis_agent.md`: Added BEAM citation framework (Background, Exhibit, Argument, Method) integration — helps distinguish types of sources when building synthesis.
- Updated `methodology_advisor_agent.md`: Added "measurement invariance testing" decision tree for comparative studies; added SEM vs. PLS-SEM selection criteria based on research context.
- Updated `report_compiler_agent.md`: Added "Epistemic Status" section to all reports (adapted from LessWrong norms) — forces explicit confidence calibration.

**`deep-research/references/`** (new: 3 files)
- `cognitive_frameworks.md`: BEAM, PICO, SPIDER, PRISMA quick references — for agents to choose appropriate search/synthesis frameworks based on research type.
- `epistemics_checklist.md`: 14-item pre-submission checklist derived from Murad et al. 2016 (hierarchy of evidence) + Gough et al. 2017 (weight of evidence) — flags low-confidence claims for explicit disclosure.
- `temporal_scope_guide.md`: Field-specific recency standards — e.g., technology fields: 5 years, humanities: 20 years, foundational theory: no limit. Reduces temporal anchoring bias.

**`academic-paper/agents/`** (updated: 2 agents)
- Updated `draft_writer_agent.md`: Added "Signposting Protocol" — mandatory transition sentences between major sections; structural echo (repeat key thesis term in each section intro).
- Updated `abstract_writer_agent.md`: Now enforces IMRaD micro-structure within abstracts: 1 sentence background, 1-2 methods, 1-2 results, 1 implication — prevents vague abstracts.

**`academic-paper/references/`** (new: 1 file)
- `signposting_guide.md`: 8 signposting patterns with examples (direction, summary, contrast, elaboration, exemplification, transition, meta-commentary, synthesis).

**`academic-paper-reviewer/agents/`** (updated: 1 agent)
- Updated `editorial_synthesizer_agent.md`: Added "Recommendation Calibration" — cross-checks major/minor/reject recommendation against evidence density (reject requires ≥2 major flaws, major revision requires ≥1 major flaw).

**`academic-paper-reviewer/references/`** (new: 2 files)
- `review_quality_rubric.md`: 5-dimension rubric for evaluating review quality (specificity, constructiveness, evidence-based, proportionality, actionability). For calibration mode.
- `common_review_errors.md`: 12 documented review errors from Tomkins et al. 2017 (NIPS experiment) + Langford & Guzdial 2015 — sycophancy, anchoring, scope creep, etc.

**`shared/`** (new: 2 files)
- `anti_sycophancy_protocol.md`: Cross-skill anti-sycophancy rules (v3.0 formalized) — includes concession threshold (4/5), frame-lock detection patterns, and rebuttal scoring rubric.
- `collaboration_depth_rubric.md`: 4-dimension rubric + 5-zone classification from Wang & Zhang 2026 IJETHE. For v3.5 Collaboration Depth Observer.

**`deep-research/SKILL.md` token budget**: −84 lines (10%). Target: keep SKILL.md under 700 lines.

---

## 2026-03-30

### v3.0 — Core Release

- Anti-sycophancy protocols (DA agents score rebuttals 1-5 before conceding)
- Intent detection in Socratic Mentor
- Cross-model verification via `ARS_CROSS_MODEL` env var
- AI Self-Reflection Report at Stage 6

---

*For full version history and technical specs, see `docs/` directory.*
