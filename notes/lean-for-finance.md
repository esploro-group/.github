← [Esploro Group on GitHub](https://github.com/esploro-group)

# Lean for finance

Finance runs on rules that have to hold every time. A promotion must not go out unless an exemption applies. An approver must not approve their own entry. A backtest must not use tomorrow's prices. A model's training data must not overlap its test data. Today, people check these rules with tests and reviews, and tests only cover the cases someone thought of.

[Lean](https://lean-lang.org/) is a programming language with a built-in proof checker. When you state a rule in Lean ("an unknown fact can never lead to *compliant*"), Lean accepts it only after a small, well-studied program called the kernel has checked every step of the proof. Once accepted, the rule holds for every possible input, not just the ones in a test suite.

**Lean for finance** is our name for putting that checker behind finance software: regulation, controls, pricing and model validation.

```mermaid
flowchart TB
    A["You ask in plain words<br/>(Claude Code or Codex)"] --> B["The tool answers,<br/>citing the exact rule"]
    B --> C["Behind the answer:<br/>a proof about the rule"]
    C --> D{"Lean kernel<br/>checks every step"}
    D -->|accepted| E["Holds for every input,<br/>and anyone can re-check it"]
    D -->|rejected| F["Build fails:<br/>nothing ships on a broken proof"]
```

## Why now

Coding agents such as Claude Code and Codex can now draft Lean proofs. On its own that wouldn't be enough, because nobody should trust a proof just because an AI wrote it. Lean is what makes it safe: the kernel checks the proof, so a wrong one is rejected no matter who or what wrote it. **The AI does the typing; the kernel does the trusting.**

You don't need to read Lean to benefit. If you use our tools from Claude Code or Codex, you ask a question and get an answer with the clause or rule behind it. The proofs are what stand behind that answer, and anyone (an auditor, a reviewer, a regulator) can re-run them.

## What it proves, in plain words

| Area | The property | Where | Status |
|---|---|---|---|
| Regulation | The law's text hasn't changed under the model (every cited provision is pinned to its SHA-256 fingerprint) | [lexcore](https://github.com/esploro-group/lexcore) | Working |
| Regulation | "Compliant" never rests on a fact nobody knows; unknowns escalate | [lexcore](https://github.com/esploro-group/lexcore), [carveout](https://github.com/esploro-group/carveout) | Working |
| Regulation | A single decision (these facts, this rule, this verdict) is certified by the kernel and can be re-checked later | [carveout](https://github.com/esploro-group/carveout) `certify` | Working |
| Agent actions | AI agents are checked against the same carveout rule packs, so a decision can be certified the same way | [regulog](https://github.com/esploro-group/regulog) with carveout | Working |
| Agent actions | Every action the agent's rule engine allowed really follows from its rules and facts | [regulog#70](https://github.com/esploro-group/regulog/issues/70) | Open |
| Controls | Nobody approves their own entry; amounts over the materiality threshold always reach a human | [closegate#97](https://github.com/esploro-group/closegate/issues/97), [#98](https://github.com/esploro-group/closegate/issues/98) | Open |
| Backtesting | A signal's value at time *t* uses only data up to *t* | [sigc#99](https://github.com/esploro-group/sigc/issues/99) | Open |
| Model validation | Walk-forward splits never put future rows in the training set | [autoxgb#158](https://github.com/esploro-group/autoxgb/issues/158) | Open (good first issue) |
| Fixed income | Exactly when the 30/360 and 30E/360 day counts disagree | [bondfoundry#120](https://github.com/esploro-group/bondfoundry/issues/120) | Open (good first issue) |
| Hedging | Which hedge orders the compliance check blocks, stated as theorems | [eventindex#80](https://github.com/esploro-group/eventindex/issues/80) | Open |

Six worked examples from lexcore and carveout, with the Lean and the output side by side, are in [Why Lean?](https://github.com/esploro-group/lexcore/discussions/88).

Writing a rule down precisely tends to find problems before any proof is attempted. Drafting the issues above turned up a compliance check that let unknown jurisdictions through ([eventindex#81](https://github.com/esploro-group/eventindex/issues/81)) and a validator setting that could loop forever ([autoxgb#158](https://github.com/esploro-group/autoxgb/issues/158)).

## What a proof does not give you

- **It doesn't make the reading of a rule right.** The kernel checks the consequences of a reading. Whether the reading matches the law or market practice is a question for people who know the law or the market, which is why every interpretation is written down next to the words it rests on.
- **It doesn't make the inputs true.** Give it wrong facts and it will faithfully prove the wrong conclusion.
- **A model is not the running code.** Where the Lean model and the production code are separate, we compare them by differential testing (carveout does this today; [closegate#98](https://github.com/esploro-group/closegate/issues/98) does it for the policy gate), and say so.

## Get involved

- **Start here:** [Lean for finance people in 15 minutes (lexcore#89)](https://github.com/esploro-group/lexcore/issues/89) and [read a Lean certificate line by line (carveout#60)](https://github.com/esploro-group/carveout/issues/60). Both are good first issues.
- **Write Lean, or want to learn with Claude Code or Codex?** Every issue labelled [`lean-for-finance`](https://github.com/search?q=org%3Aesploro-group+is%3Aissue+is%3Aopen+label%3Alean-for-finance&type=issues) says what to prove, in plain words, and how to check it with `lake build`.
- **Talk about it:** the [Lean for finance announcement](https://github.com/orgs/esploro-group/discussions/13) is the place for questions and ideas.
- **Know the law, the controls or the market?** No Lean needed: check a reading against the text ([lexcore#13](https://github.com/esploro-group/lexcore/issues/13)), or tell us where a rule doesn't match practice with the *Domain review* form in any repository.

Comment on an issue to claim it. Questions go to [Discussions](https://github.com/orgs/esploro-group/discussions). Nothing here is legal or investment advice.
