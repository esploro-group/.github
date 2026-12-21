← [Esploro Group on GitHub](https://github.com/esploro-group)

# Where AI meets finance

AI is changing two things in finance: how ideas are found, and who acts on them. In both cases the hard part isn't the model. It's knowing whether you can trust what the model produced. That's where we build.

**Quant + AI.** Language models can now propose, code and backtest a trading idea in minutes. That's a real advance, and also a trap: an agent that tries a thousand variants will find one that looks brilliant by chance. Look-ahead leakage, selection bias and overfitting don't go away with better models; they get faster. We work on making research with AI honest:

- signal languages designed so a backtest can't see the future;
- walk-forward validation and out-of-time holdouts by default;
- an estimate of the probability that a backtest is overfit, reported with the result;
- model cards that say how far each number can be trusted, and where it stops applying.

Projects: [sigc](https://github.com/esploro-group/sigc) for signals and backtests, [autoxgb](https://github.com/esploro-group/autoxgb) for validated ML on financial data, and [eventindex](https://github.com/esploro-group/eventindex) for event probabilities as a risk input.

**Finance + regulation + AI.** AI agents are starting to post journal entries, route orders, draft client communications and handle onboarding. Every one of those is a regulated activity, and the rules didn't stop applying because the actor is a model: the EU AI Act, DORA, the FCA's Consumer Duty and SEC rules all expect accountability, human oversight and an audit trail. A probabilistic model can't be its own control. Our approach is to put deterministic controls around it:

- a policy gate that every action passes through;
- segregation of duties between agents and humans;
- human sign-off above materiality;
- rules that fail closed when a fact is missing;
- a record of every decision that cites the clause behind it, mapped to the frameworks a supervisor will ask about.

Projects: [closegate](https://github.com/esploro-group/closegate) for the financial close, [bondfoundry](https://github.com/esploro-group/bondfoundry) for the fixed-income desk, [shadowdesk](https://github.com/esploro-group/shadowdesk) for an agent-run trading desk on your own account (equities, options and crypto), where a fixed risk gate decides every proposal, [regulus](https://github.com/esploro-group/regulus) for agents under EU and UK rules, [eventindex](https://github.com/esploro-group/eventindex) for policy-checked hedges, [regulog](https://github.com/esploro-group/regulog) for compliance checks inside agent frameworks, [carveout](https://github.com/esploro-group/carveout) for fail-closed rule packs whose decisions the Lean kernel checks, and [lexcore](https://github.com/esploro-group/lexcore) for the regulation itself, pinned to its source text and formalised in Lean 4.

**Training and testing compliance models.** Some firms fine-tune their own models on regulation text, so that an assistant answers questions about the rules and names the provision it relied on. Two things go wrong easily: the training data loses track of which text it came from, and test questions leak into training, so the score flatters the model. [regllm](https://github.com/esploro-group/regllm) turns regulation text into training and test records that carry the provision id and a hash of the source text, keeps test provisions out of training, writes the files that the major fine-tuning services accept, and scores a tuned model's answers with one fixed rule. It does not train or host models, and a high score shows that a model cites and repeats the source well, not that it is right about the law.

The regulators whose expectations we build to are covered in [where the standards are set](regulators.md).
