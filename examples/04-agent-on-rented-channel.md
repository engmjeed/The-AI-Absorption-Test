# Example 04 — Task Agent on a Rented Channel

An educational example using **The AI Absorption Test**. Added in v0.3.0 to show what the Absorber Map and Critical Dependency add to a result.

## Product archetype
A personal task agent that users reach only through a third-party messaging app. It books, buys, and schedules through the user's connected accounts. The owner of the messaging app offers its own general assistant inside the same app.

This is an archetype, not a claim about a specific company.

## Assumptions
- The agent has no application of its own; the message thread is its interface.
- Models are swappable suppliers.
- Connected accounts, user context, and a transaction history accumulate with use.
- The channel owner sets the terms for third-party assistants and can change them.

## Absorber Map

| Absorber | What it would absorb | Likelihood |
|---|---|---|
| General model or assistant | Understanding the request, planning, and executing tasks through connected accounts | High |
| Platform or channel owner | The whole conversation surface: it can ship the same agent natively or restrict third-party assistants | High |
| Incumbent product that bundles the feature | Task execution inside the mail, calendar, and commerce apps the user already uses | Medium |
| The customer's own agents | Not applicable for a consumer product | Not applicable |

## Evaluation

| Dimension | Score (0–4) | Weight | Weighted |
|---|---:|---:|---:|
| Absorption Resistance | 1 | 20 | 5.0 |
| AI Progress Advantage | 2 | 15 | 7.5 |
| Compounding Assets | 2 | 15 | 7.5 |
| Workflow Integration | 2 | 15 | 7.5 |
| Replication Difficulty | 2 | 10 | 5.0 |
| AI-Expanded Problem | 2 | 10 | 5.0 |
| Model Independence | 4 | 5 | 5.0 |
| Defensive Path | 2 | 10 | 5.0 |
| **Total** |  | **100** | **47.5** |

## Verdict
🟠 **At risk of absorption — 47.5/100**

## Critical Dependency
**Severe.** The channel owner can restrict or reprice third-party assistants, and it offers a competing assistant in the same app.

## What v0.3.0 changes in this result
The score is the same under v0.2.1 and v0.3.0. Under v0.2.1 the report shows Model Independence at 4/4, so the product reads as one with replaceable suppliers, and the party that can switch it off appears nowhere. Under v0.3.0 the report names that party, marks the dependency Severe, and rules out `build_as_is`.

## Biggest absorption risk
The channel owner ships the same agent natively, or closes the channel to third-party assistants, before the product owns anything outside the conversation.

## Strongest defensible asset
Transaction history and merchant relationships, to the extent they exist outside the channel.

## Best modification
Own a surface the channel owner cannot close, and an execution and payment layer that other assistants can call, so the channel becomes one entry point among several.

## Build decision
`redesign_before_building`

## Decisive question
If the channel owner's assistant performed the same tasks natively tomorrow, would users and merchants still have a reason to route through this product?
