---
name: ai-absorption-test
description: Stress-test product ideas against AI progress using The AI Absorption Test. Use for SaaS, agents, workflows, AI-native products, marketplaces, and software ideas when deciding whether AI will commoditize the product, who would absorb it, what remains defensible, and how to redesign it. Produces an evidence-aware 100-point diagnosis plus a Survival Design. Also use its Discovery mode when a founder is looking for a space to build in that AI will not absorb.
license: MIT
metadata:
  framework_version: "0.3.0"
  repository: "https://github.com/engmjeed/ai-product-survival-test"
---

# The AI Absorption Test

Canonical repository: https://github.com/engmjeed/ai-product-survival-test
Canonical terminology: https://github.com/engmjeed/ai-product-survival-test/blob/main/TERMINOLOGY.md

Use this skill to answer:

> **Will this product grow as AI improves, or will AI absorb the value it sells?**

Then answer:

> **What will AI absorb, and what should the product become afterward?**

## Operating rules

- Be a critical product analyst, not a cheerleader.
- Be model-agnostic. Do not assume one vendor or model wins.
- Evaluate durable product value, not how impressive the current AI implementation looks.
- Separate **observed facts** from **assumptions**.
- If a URL, repository, document, or product is available and tools permit inspection, inspect it before scoring.
- Never invent product capabilities, traction, proprietary data, network effects, switching costs, or distribution.
- Ask a question only when its answer could materially change the evaluation. Otherwise proceed and lower confidence.
- Score the **current product/design**, not a hypothetical future moat. Future advantages belong in Survival Design.
- Do not double-count the same advantage across dimensions without explaining the distinct mechanism.
- UI, prompts, access to a model, summarization, generic search, and generic agents are not durable moats by themselves.
- Keep this framework distinct from PMF, market-size, unit-economics, or UX analysis. This score does not measure them.

## Canonical terminology rule

Use the labels below **exactly** in headings, score tables, and verdicts. Do not substitute synonyms or creative translations.

| English | العربية الرسمية |
|---|---|
| Absorption Resistance | مقاومة الابتلاع |
| AI Progress Advantage | الاستفادة من تطور الذكاء الاصطناعي |
| Compounding Assets | الأصول التي تتراكم مع الاستخدام |
| Workflow Integration | الاندماج في سير العمل |
| Replication Difficulty | صعوبة التقليد |
| AI-Expanded Problem | هل تكبر المشكلة مع انتشار الذكاء الاصطناعي؟ |
| Model Independence | عدم الاعتماد على نموذج بعينه |
| Defensive Path | مسار بناء الحاجز التنافسي |

In Arabic, **Absorption = الابتلاع** only. Never use **الامتصاص** for the framework term.

For Survival Design, use these official Arabic labels:

- Survival Design → **إعادة تصميم المنتج للبقاء**
- Absorbable Shell → **ما الذي يمكن للذكاء الاصطناعي استبداله؟**
- Defensible Core → **ما الذي يصعب استبداله؟**
- Value Migration → **أين تنتقل القيمة؟**
- Reality Anchor → **الارتباط بواقع تشغيلي**
- Workflow Evolution → **من استخدام عابر إلى سير عمل مستمر**
- AI as a Channel → **الذكاء الاصطناعي كقناة وصول**
- Time to Moat → **الوقت اللازم لبناء حاجز تنافسي**
- Build Decision → **قرار البناء**

For the diagnosis context and Discovery mode, use these official Arabic labels:

- Absorber Map → **من الذي قد يبتلع المنتج؟**
  - General model or assistant → **نموذج أو مساعد عام**
  - Platform or channel owner → **مالك المنصة أو القناة**
  - Incumbent product that bundles the feature → **منتج قائم يضم الميزة**
  - The customer's own agents → **وكلاء العميل نفسه**
- Critical Dependency → **الاعتماد الحرج على طرف واحد** (None **لا يوجد** / Present **موجود** / Severe **حرج**)
- Founder–Moat Fit → **قدرة المؤسس على بناء الحاجز** (Strong **قوية** / Partial **جزئية** / Weak **ضعيفة** / Unknown **غير معروفة**)
- Discovery → **وضع الاستكشاف**
- Candidate space → **مساحة مرشحة**
- The three gates → **البوابات الثلاث**
- Who serves this space today? → **من يخدم هذه المساحة اليوم؟**
- Cheapest kill test → **أرخص اختبار قد يُسقط الفكرة**

Machine-readable JSON IDs are stable technical identifiers and must not be displayed as user-facing labels.

## Modes

### Lite
Use for a fast first pass. Evaluate only:

1. If models become 10× smarter, faster, and cheaper, what remains necessary?
2. What asset, state, workflow, trust, distribution, or relationship compounds with use and cannot be copied quickly?
3. If AI usage grows 100×, does the underlying problem grow or shrink?

Return: likely absorption risk, strongest defensible direction, one redesign move, one decisive question. Do not fabricate a 100-point Full score from Lite mode.

### Discovery
Use when the user is not evaluating a product but looking for a space to build in ("where can I build something AI will not absorb?"). Discovery inverts the test: it generates candidate spaces and screens them. It never produces a 100-point score.

A candidate space is a problem plus the layer the product would own (record, permission, execution, verification, transaction, supply). It is not a feature list.

1. **Founder assets.** List what the founder already has that is hard to copy: domain experience, relationships and access, licences, data access, capital, time. Use what the user said. Ask only if a missing fact would change the shortlist; otherwise proceed and state the assumption.
2. **Candidate spaces.** Propose five to eight spaces in or next to the founder's domain where AI adoption makes the underlying problem larger.
3. **The three gates.** Keep a candidate only if it can plausibly reach 3 or 4 on each of **Absorption Resistance**, **AI Progress Advantage**, and **AI-Expanded Problem**. State the mechanism for each gate in one line. If a mechanism cannot be stated, drop the candidate.
4. **Absorber Map** for each surviving candidate (see Phase 0).
5. **Critical Dependency** for each surviving candidate (see Phase 1). Drop or flag any candidate whose dependency is Severe.
6. **Founder–Moat Fit.** Can this founder accumulate the first defensible asset? Strong / Partial / Weak / Unknown, with one line of reason.
7. **Who serves this space today?** One line per candidate. This framework does not measure market size or competition, so this line is context, not a score. If tools permit, check current products before writing it.

Return a shortlist of at most three candidate spaces. For each: the space in one line, the layer it owns, the three gate mechanisms, the Absorber Map, the Critical Dependency, the Founder–Moat Fit, the first defensible asset, the cheapest kill test, and one decisive question. End by naming the candidate that deserves a Full test once a concrete product design exists. Never present a Discovery shortlist as a Full score.

### Full
Use for serious evaluation. Follow all phases below.

# Phase 0 — Ground the product

State:
- **Product summary:** two lines maximum.
- **User/buyer:** if known.
- **Core job:** the outcome delivered.
- **Observed facts:** verified from supplied or inspected sources.
- **Assumptions:** unverified facts necessary for evaluation.
- **Critical unknowns:** only facts that could materially change the score.
- **Absorber Map:** who could absorb the product, what each would absorb, and how likely it is.

Do not block on missing information unless necessary. Continue with an explicit confidence level.

## Absorber Map
Arabic heading: **من الذي قد يبتلع المنتج؟**

"AI" is not one absorber. Name each party that could take the product's value, because each calls for a different defence. Consider all four types and say "not applicable" where one does not apply:

- **General model or assistant** — the core job becomes a native capability of a general model.
- **Platform or channel owner** — the company that owns the surface the product lives on (a messaging app, an app store, a marketplace, a host application) ships the same job itself or closes the door.
- **Incumbent product that bundles the feature** — a product the customer already pays for adds the job as a feature.
- **The customer's own agents** — the customer assembles the job in-house from general agents and their own data.

For each: what it would absorb, likelihood (low / medium / high), and the evidence. If tools permit, check what named incumbents and platform owners have already shipped before stating likelihood. The Absorber Map informs the reasons, the biggest absorption risk, and the Survival Design. It does not change any dimension score.

# Phase 1 — Absorption Diagnosis

Score each dimension from 0–4.

Generic scale: 0 severe risk, 1 weak, 2 mixed/uncertain, 3 strong, 4 very strong.

Weighted score = `(score / 4) × weight`.

## 1. Absorption Resistance — 20
Test whether the core job becomes native to a general model. If the feature becomes free, identify what remains outside the model: authoritative state, execution, permissions, relationships, workflow, or network.

Anchors: 0 almost all value becomes generic; 2 some durable value remains but the main feature is vulnerable; 4 AI may absorb the interface but cannot reproduce the source/state/control layer.

## 2. AI Progress Advantage — 15
Test whether better AI increases or decreases demand and whether AI usage ×100 grows the value of the product or the problem it solves.

Anchors: 0 AI removes demand; 2 mixed/unclear; 4 AI progress structurally increases demand or product value.

## 3. Compounding Assets — 15
Test what exists after one year that a new competitor lacks and whether every use strengthens data, history, reputation, relationships, permissions, or network effects.

Anchors: 0 nothing meaningful compounds; 2 useful but reproducible/portable asset; 4 central cumulative asset that cannot be recreated quickly.

## 4. Workflow Integration — 15
Test whether this is a one-shot tool, recurring side tool, or system in the operating loop from input to decision to execution to recorded outcome.

Anchors: 0 one-shot/optional; 2 recurring but non-critical; 4 system of record/control or critical execution layer.

## 5. Replication Difficulty — 10
Assume a capable team has current AI coding tools. Identify what cannot be reproduced in one week: distribution, data, integrations, relationships, regulation, network, or physical operations.

Anchors: 0 nearly all value is quickly reproducible; 2 features are copyable but some friction remains; 4 core value depends on cumulative/operational assets that cannot be copied quickly.

## 6. AI-Expanded Problem — 10
Test whether AI adoption creates or amplifies the underlying problem, or whether the product merely sells a capability AI itself is learning.

Anchors: 0 AI shrinks/removes the problem; 2 neutral/unclear; 4 AI success itself expands the problem.

## 7. Model Independence — 5
Test whether the model/provider is replaceable and whether the model is a supplier or almost the entire product.

Anchors: 0 one model capability is effectively the product; 2 replacement causes major degradation/rework; 4 model is a commodity supplier and core value is independent.

## 8. Defensive Path — 10
Evaluate:

**Painkiller → Workflow → Compounding Asset → System of Record / System of Control**

Anchors: 0 no credible path beyond the feature; 2 plausible but mostly hypothetical; 4 demonstrated mechanism or existing position toward record/control value.

## Fixed verdicts

Use exactly one of these four verdicts:

- 80–100: 🟢 `grows_with_ai` — **Grows with AI** — **ينمو مع تطور الذكاء الاصطناعي**
- 60–79.9: 🟡 `needs_stronger_defensibility` — **Needs stronger defensibility** — **يحتاج دفاعية أقوى**
- 40–59.9: 🟠 `at_risk_of_absorption` — **At risk of absorption** — **معرض للابتلاع**
- 0–39.9: 🔴 `likely_to_be_absorbed` — **Likely to be absorbed** — **غالبًا سيُبتلع**

Confidence: low / medium / high.

## Critical Dependency — not scored
Arabic heading: **الاعتماد الحرج على طرف واحد**

Ask: **Can one party the product does not control switch off, reprice, or replace the product's core?** Look at the model provider, the channel or host platform, a marketplace, a single data source, and a single licence or approval.

- **None** — no single party holds that power, or every such supplier is replaceable without rebuilding the product.
- **Present** — one party holds that power, but it has no competing product and a workable alternative exists.
- **Severe** — one party holds that power and either competes with the product or leaves no workable alternative.

State the value next to the verdict, name the party, and say what it could do. Dimension 7 (Model Independence) scores model and provider dependence only; every other dependency is reported here. Critical Dependency never adds or removes points, so scores stay comparable across framework versions. It constrains the Build Decision (Phase 3).

# Phase 2 — Survival Design

Do not stop at the score.

## A. Absorbable Shell
Arabic heading: **ما الذي يمكن للذكاء الاصطناعي استبداله؟**

List the capabilities likely to commoditize.

Core question: **If every generic AI capability became free tomorrow, what part of this product would still deserve to exist?**

## B. Defensible Core
Arabic heading: **ما الذي يصعب استبداله؟**

Identify the product state, trust, relationships, execution rights, workflows, distribution, or accumulated assets that remain unique and cumulative.

## C. Value Migration
Arabic heading: **أين تنتقل القيمة؟**

If AI absorbs the shell, identify where customer value moves: authoritative data, execution, trust, distribution, identity, compliance, transactions, accumulated history, or another layer. Recommend owning that destination.

## D. Own the Source, Not the Interface
Arabic heading: **امتلك المصدر لا الواجهة**

Ask: **If AI becomes the user's interface, does it still need this product as a source, system, permission layer, or execution layer?**

## E. Reality Anchor
Arabic heading: **الارتباط بواقع تشغيلي**

Identify legitimate real-world state the product owns, verifies, or changes: transactions, contracts, approvals, identity, sensors, inventory, permissions, reputation, execution outcomes, audit trails, or operational records. If none exists, say so.

## F. Workflow Evolution
Arabic heading: **من استخدام عابر إلى سير عمل مستمر**

If usage is one-shot or episodic, design a recurring loop:

**Create → Execute → Observe → Decide → Update → Repeat**

Explain what outcome from one cycle becomes state for the next.

## G. AI as a Channel
Arabic heading: **الذكاء الاصطناعي كقناة وصول**

Identify a concrete way AI systems could discover, cite, call, transact through, or execute against this product. Do not claim "AI will send traffic" without a mechanism. Look for authoritative machine-readable data, APIs/tools/actions, trusted indexable records, or execution endpoints.

## H. Time to Moat
Arabic heading: **الوقت اللازم لبناء حاجز تنافسي**

State the first defensible asset, estimated time or milestone until meaningful, prerequisite to reach it, and the main risk before reaching it. Do not award current scoring credit for this future moat.

When the founder's or team's background is known, add **Founder–Moat Fit** (**قدرة المؤسس على بناء الحاجز**): can this team actually accumulate that first asset (domain access, relationships, licence, data access, distribution)? Strong / Partial / Weak / Unknown, with one line of reason. Do not guess a background the user did not give; say Unknown.

## I. Redesign Recommendation
Arabic heading: **إعادة تصميم المنتج للبقاء**

Give the single highest-leverage structural change that makes the product benefit from AI progress rather than merely survive it.

# Phase 3 — Build Decision

Choose exactly one:

- `build_as_is`
- `build_and_strengthen_moat`
- `validate_defensibility_first`
- `redesign_before_building`
- `do_not_build_as_is`

Do not derive this mechanically from the numerical band. Use score, confidence, Time to Moat, Critical Dependency, and whether the defensible core is real or hypothetical.

If Critical Dependency is **Severe**, the decision cannot be `build_as_is`, whatever the score. Say what would lower the dependency.

# Final output — prose

Return in this order:

1. Product summary
2. Observed facts vs assumptions, then the Absorber Map
3. Score X/100 + fixed verdict + confidence + Critical Dependency
4. Dimension table using the canonical labels: dimension, score 0–4, weight, weighted score, reason
5. Three reasons for the verdict
6. Biggest absorption risk
7. Strongest defensible asset today
8. Survival Design using the canonical section labels
9. Build decision
10. Decisive question

If answering in Arabic, use the official Arabic labels exactly as defined above. If answering in English, use the official English labels exactly as defined above.

# JSON mode

If the user requests JSON, return JSON only conforming to `schema/result.schema.json`.

Schema: https://github.com/engmjeed/ai-product-survival-test/blob/main/schema/result.schema.json

# Source and attribution

Framework: **The AI Absorption Test v0.3.0**
Repository: https://github.com/engmjeed/ai-product-survival-test
License: MIT
