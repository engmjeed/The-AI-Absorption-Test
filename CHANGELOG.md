# Changelog

## v0.3.0 — Who absorbs, critical dependency, Discovery

Evaluation problem: the eight dimensions ask whether "AI" absorbs a product, but do not say who. A product can score 4/4 on Model Independence while a channel owner with a competing assistant can switch it off, and that party appears nowhere in a v0.2.1 report. The framework also had no way to help a founder who has no product yet and is looking for a space to build in.

- Added the **Absorber Map** (**من الذي قد يبتلع المنتج؟**) to Phase 0 of the Full test: general model or assistant, platform or channel owner, incumbent product that bundles the feature, the customer's own agents.
- Added **Critical Dependency** (**الاعتماد الحرج على طرف واحد**), reported next to the verdict as None / Present / Severe. It is not scored. A Severe value rules out `build_as_is`.
- Added **Discovery** mode (**وضع الاستكشاف**) with `DISCOVERY_AR.md` and `DISCOVERY_EN.md`: candidate spaces screened through three gates (Absorption Resistance, AI Progress Advantage, AI-Expanded Problem), with no 100-point score.
- Added an optional **Founder–Moat Fit** line (**قدرة المؤسس على بناء الحاجز**) under Time to Moat, and as a step in Discovery.
- Clarified that Model Independence covers the model and its provider only.
- Added `examples/04-agent-on-rented-channel.md`, where the score is identical under v0.2.1 and v0.3.0 and the new fields change the Build Decision.
- Updated JSON Schema to v0.3.0: `absorber_map` and `critical_dependency` are required; `time_to_moat.founder_moat_fit` is optional; a Severe dependency cannot validate with `build_as_is`.
- Dimensions, weights, verdict bands, and existing machine-readable IDs are unchanged. Scores remain comparable with v0.2.1.

## v0.2.1 — Canonical terminology

- Added `TERMINOLOGY.md` as the language source of truth.
- Standardized English and Arabic dimension names across the framework.
- Replaced ambiguous labels such as **AI Growth Alignment**, **Workflow Depth**, **Replication Resistance**, and **AI-Created Problem Tailwind** with clearer product-language labels.
- Standardized Arabic product terminology, including **صعوبة التقليد**، **الاندماج في سير العمل**، **الارتباط بواقع تشغيلي**، and **الوقت اللازم لبناء حاجز تنافسي**.
- Fixed the four public verdict labels in English and Arabic.
- Added a strict terminology rule to `SKILL.md` so agents do not invent synonyms or literal translations.
- Kept machine-readable JSON IDs stable for backward compatibility.

## v0.2 — Diagnose → Redesign

- Added **The Absorption Principles**.
- Added **Survival Design** after every Full diagnosis.
- Added **Value Migration**, **Own the Source, Not the Interface**, **Reality Anchor**, **Episodic → Workflow**, **AI as a Channel**, **Time to Moat**, and **Absorbable Shell / Defensible Core**.
- Added dimension-specific scoring anchors in `SCORING.md`.
- Added a self-contained agent `SKILL.md`.
- Added evidence discipline: observed facts vs assumptions, current-state scoring, and no double counting.
- Updated Lite mode to avoid false numerical precision.
- Updated JSON Schema to v0.2 with `survival_design` and `build_decision`.
- Updated the structured example and contribution rules.

## v0.1 — Initial framework

- Introduced The Absorption Rule.
- Added eight weighted dimensions totaling 100 points.
- Added Arabic and English Full/Lite prompts, examples, JSON output, and MIT licensing.
