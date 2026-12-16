<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/esploro-group/.github/main/profile/assets/wordmark-dark.png">
    <img src="https://raw.githubusercontent.com/esploro-group/.github/main/profile/assets/wordmark-light.png" alt="Esploro Group" width="400">
  </picture>
</p>

<p align="center"><b>We find where value is migrating.</b><br>
Evidence-first investment research, and the open-source tools we build to do it.</p>

<p align="center">
  <a href="https://www.esploro.group">esploro.group</a> ·
  <a href="https://www.esploro.group/method/">The method</a> ·
  <a href="https://www.esploro.group/insights/">Insights</a> ·
  <a href="mailto:hello@esploro.group">hello@esploro.group</a>
</p>

---

Profit doesn't stay put. It moves along the value chain: from commodity to specialty, from hardware to the layer that controls the customer. **Esploro** studies where it is moving in public equities, starting with the United States and India. Every observation is traced back to the sentence in the primary filing it came from.

### Where we look

Value migration is the core of the research, but we follow it beyond listed equities. We are especially interested in markets that are turning into benchmarked, programmatically tradable asset classes:

- **Prediction markets.** Event contracts are becoming a priced, cross-venue source of probabilities. We are interested in what they say about timing, regulatory and macro risk, and where the value in their market structure will settle.
- **GPU compute markets.** Compute is moving from long, opaque contracts towards spot pricing, indices and financial products. We follow who captures the margin as that happens.
- **Asset tokenisation.** Tokenised equities, T-bills, gold and stablecoins are moving ownership and settlement onto new rails. We are interested in which layer of that stack ends up controlling the customer.

### Where AI meets finance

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

Projects: [closegate](https://github.com/esploro-group/closegate) for the financial close, [bondfoundry](https://github.com/esploro-group/bondfoundry) for the fixed-income desk, [regulus](https://github.com/esploro-group/regulus) for agents under EU and UK rules, and [eventindex](https://github.com/esploro-group/eventindex) for policy-checked hedges.

**Where the standards are set.** A few regulators decide what "good" looks like for AI in finance, and the rest of the world tends to follow them. We build to their expectations first:

- **United Kingdom.** The FCA pioneered the regulatory sandbox, and it now runs live testing for AI in financial services. Its Consumer Duty judges firms by the outcomes customers actually get, whether a person or a model served them. The PRA's model risk principles set the bar for banks' models, AI included. [regulus](https://github.com/esploro-group/regulus) maps its controls to FCA and PRA expectations.
- **Singapore.** MAS set out the FEAT principles (fairness, ethics, accountability and transparency) for AI in finance. Through Veritas and Project MindForge it worked with the industry on tooling to assess AI and on a risk framework for generative AI, and it has since proposed supervisory guidelines on AI risk management. It is one of the clearest examples of a regulator and an industry building the tooling together. We don't encode MAS rules yet. If you know them, [mapping our controls to MAS expectations](https://github.com/esploro-group/regulus/issues/84) is one of the most useful things you could bring here.
- **India.** In December 2026 the Reserve Bank of India set out its expectations for AI in two documents. The first is its Model Risk Management Guidance, which takes effect in April 2027 and treats AI models and chatbots as models to validate. It sets specific safeguards for agentic AI: limits on permitted actions, prior authorisation, least privilege, end-to-end traceability and kill switches. The second is its guidance on responsible adoption of AI, which covers telling customers when AI is used and giving them access to a human. India is one of the two markets our research covers, and we're mapping our controls to both documents. Contributions are welcome for [regulus](https://github.com/esploro-group/regulus/issues/85), [closegate](https://github.com/esploro-group/closegate/issues/79) and [autoxgb](https://github.com/esploro-group/autoxgb/issues/121).
- **European Union.** The AI Act and DORA turn AI and operational resilience into enforceable obligations, with credit scoring treated as a high-risk use.
- **United States.** SEC and FINRA rules on communications, best interest and market access apply to automated systems as they do to people.

Our controls are written so that the evidence one regulator asks for can be produced for another. One audit trail, mapped to several frameworks, beats a separate project per jurisdiction.

If you work on either problem, as a quant, an ML engineer, a compliance or risk practitioner, or a researcher, we'd like to hear from you in [Discussions](https://github.com/orgs/esploro-group/discussions).

### How we work

- **Primary sources only.** If a claim can't be traced to a filing, it doesn't go in.
- **Method before picks.** We publish the framework and teach it before we publish any view on a named company.
- **Built for audit.** Our tools record every decision and the rule behind it, because regulated finance requires that.

### Open source

We need tooling that is reproducible, auditable and safe to put in front of a regulator. When that tooling is useful on its own, we open-source it.

| project | what it does | site |
|---|---|---|
| **[sigc](https://github.com/esploro-group/sigc)** | The quant's compiler: write an alpha idea in a small signal language, then backtest it and run it in production on the same runtime. Rust. | [sigc.esploro.group](https://sigc.esploro.group) |
| **[closegate](https://github.com/esploro-group/closegate)** | The policy chokepoint for finance AI agents. Every write an agent attempts goes through one policy gate: segregation of duties, materiality rules, human sign-off, and an append-only audit log citing the clause that decided it. MCP server included. | [closegate.esploro.group](https://closegate.esploro.group) |
| **[bondfoundry](https://github.com/esploro-group/bondfoundry)** | An AI assistant for the buy-side fixed-income desk: bond pricing and risk, FIX order checks, and policy-gated tools mapped to the FINOS AI Governance Framework v2.0. MCP server included. | [bondfoundry.esploro.group](https://bondfoundry.esploro.group) |
| **[regulus](https://github.com/esploro-group/regulus)** | The EU and UK compliance plane for Google ADK: audit trail, retention, kill switch, model-risk tiering and framework-mapped evidence for agents under the FCA, PRA, DORA and the EU AI Act. Java. | |
| **[autoxgb](https://github.com/esploro-group/autoxgb)** | AutoML for financial tabular data on XGBoost: walk-forward validation and an out-of-time holdout by default, SHAP explanations and a model card with every model. CLI, Python and scikit-learn API, MCP server and a local web UI. Python. | |
| **[eventindex](https://github.com/esploro-group/eventindex)** | Event-risk toolkit for treasury and risk teams: model exposures to dated regulatory and macro events, check a hedge against a compliance policy, and simulate its effect on budget-at-risk, with a signed audit trail. REST API, MCP server and Python SDK. Rust. | |

### Esploro Group Press

We publish open books, written in the open and checked by the people who do the work.

**[Governed by Design](https://github.com/esploro-group/governed-by-design)** is a series on building compliant AI agents in financial services.
- **UK volume (draft):** three books with law and guidance as at December 2026.
  - *Governance & Risk* for boards, risk and compliance.
  - *Architecture & Strategy* for CTOs and architects.
  - *Implementation & Operations* for engineers. It has runnable companion code.
- **Verification:** every chapter has a verification ledger listing its primary sources and the claims a practitioner should check.
- **Proposed volumes:** EU, Singapore, India, US, Hong Kong, Australia and the UAE, plus sector volumes on insurance, payments and capital markets.

**[Read it online](https://esploro-group.github.io/governed-by-design/)** · **[Download the draft PDFs](https://github.com/esploro-group/governed-by-design/releases/tag/uk-draft-2026-12)** · **[Verify a chapter](https://github.com/esploro-group/governed-by-design/issues?q=is%3Aopen+label%3Apractitioner-wanted)**

Text is CC BY-NC-SA 4.0 and code is Apache-2.0. Verifiers and contributors are named in the book's acknowledgements, or credited anonymously by role if they prefer.

### Contribute

Every open issue across our projects is on one public board: **[Esploro roadmap](https://github.com/orgs/esploro-group/projects/1)**, with a priority and a size for each.

- **New here?** Start with a [good first issue](https://github.com/search?q=org%3Aesploro-group+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues). Comment on it to claim it.
- **Build with coding agents?** [`agent-ready` issues](https://github.com/search?q=org%3Aesploro-group+is%3Aissue+is%3Aopen+label%3Aagent-ready&type=issues) name the files involved and say exactly when the work is done.
- **Researcher or student?** We keep a list of [open research questions](https://github.com/orgs/esploro-group/discussions/4) across the projects: look-ahead bias in signal languages, segregation of duties for AI agents, prompt injection through trade data, detecting look-ahead leakage in tabular features, basis risk between an event contract and a real exposure, tamper-evident audit logs that still allow GDPR erasure. A notebook, benchmark or write-up is a contribution.
- **Work in finance, risk or compliance?** You can contribute without writing code: tell us where a rule, control or calculation doesn't match the regulation or market practice, using the *Domain review* issue form in any repository. Or [verify a chapter](https://github.com/esploro-group/governed-by-design/issues?q=is%3Aopen+label%3Apractitioner-wanted) of *Governed by Design* in your jurisdiction, and be credited in the book.

Read [how to contribute](https://github.com/esploro-group/.github/blob/main/CONTRIBUTING.md) and [how to stand out as a contributor](https://github.com/esploro-group/.github/blob/main/STANDING-OUT.md), and ask anything in [Discussions](https://github.com/orgs/esploro-group/discussions). Every pull request gets a review, and contributors are credited in release notes.

<sub>Esploro publishes methodology and education. Nothing here is investment advice or a recommendation to buy or sell any security. See <a href="https://www.esploro.group/legal/">esploro.group/legal</a>.</sub>
<!-- contributors:start -->
### Contributors

Thank you to everyone who has contributed to our open-source projects.

<a href="https://github.com/Beehtrix" title="Beehtrix"><img src="https://github.com/Beehtrix.png?size=96" width="48" height="48" alt="Beehtrix"></a> <a href="https://github.com/WTFitsmemyself" title="WTFitsmemyself"><img src="https://github.com/WTFitsmemyself.png?size=96" width="48" height="48" alt="WTFitsmemyself"></a> <a href="https://github.com/mario4tier" title="mario4tier"><img src="https://github.com/mario4tier.png?size=96" width="48" height="48" alt="mario4tier"></a> <a href="https://github.com/guestgituser67" title="guestgituser67"><img src="https://github.com/guestgituser67.png?size=96" width="48" height="48" alt="guestgituser67"></a> <a href="https://github.com/sunny-chokshi" title="sunny-chokshi"><img src="https://github.com/sunny-chokshi.png?size=96" width="48" height="48" alt="sunny-chokshi"></a> <a href="https://github.com/ayushdwivedi-stack" title="ayushdwivedi-stack"><img src="https://github.com/ayushdwivedi-stack.png?size=96" width="48" height="48" alt="ayushdwivedi-stack"></a> <a href="https://github.com/Anasshaikh111" title="Anasshaikh111"><img src="https://github.com/Anasshaikh111.png?size=96" width="48" height="48" alt="Anasshaikh111"></a> <a href="https://github.com/BernardoCarvajal" title="BernardoCarvajal"><img src="https://github.com/BernardoCarvajal.png?size=96" width="48" height="48" alt="BernardoCarvajal"></a> <a href="https://github.com/hunkyukang" title="hunkyukang"><img src="https://github.com/hunkyukang.png?size=96" width="48" height="48" alt="hunkyukang"></a> <a href="https://github.com/haseemajaz" title="haseemajaz"><img src="https://github.com/haseemajaz.png?size=96" width="48" height="48" alt="haseemajaz"></a> <a href="https://github.com/Yurii201811" title="Yurii201811"><img src="https://github.com/Yurii201811.png?size=96" width="48" height="48" alt="Yurii201811"></a> <a href="https://github.com/techkayacodes" title="techkayacodes"><img src="https://github.com/techkayacodes.png?size=96" width="48" height="48" alt="techkayacodes"></a> <a href="https://github.com/exitliqllm" title="exitliqllm"><img src="https://github.com/exitliqllm.png?size=96" width="48" height="48" alt="exitliqllm"></a> <a href="https://github.com/Wareeday" title="Wareeday"><img src="https://github.com/Wareeday.png?size=96" width="48" height="48" alt="Wareeday"></a> <a href="https://github.com/alvarotechdev" title="alvarotechdev"><img src="https://github.com/alvarotechdev.png?size=96" width="48" height="48" alt="alvarotechdev"></a> <a href="https://github.com/kindragos" title="kindragos"><img src="https://github.com/kindragos.png?size=96" width="48" height="48" alt="kindragos"></a> <a href="https://github.com/raeedawer" title="raeedawer"><img src="https://github.com/raeedawer.png?size=96" width="48" height="48" alt="raeedawer"></a> <a href="https://github.com/jay23606" title="jay23606"><img src="https://github.com/jay23606.png?size=96" width="48" height="48" alt="jay23606"></a> <a href="https://github.com/MarioZhang420" title="MarioZhang420"><img src="https://github.com/MarioZhang420.png?size=96" width="48" height="48" alt="MarioZhang420"></a> <a href="https://github.com/jayoss152" title="jayoss152"><img src="https://github.com/jayoss152.png?size=96" width="48" height="48" alt="jayoss152"></a> <a href="https://github.com/Aschenbath" title="Aschenbath"><img src="https://github.com/Aschenbath.png?size=96" width="48" height="48" alt="Aschenbath"></a> <a href="https://github.com/Moaz-Khur" title="Moaz-Khur"><img src="https://github.com/Moaz-Khur.png?size=96" width="48" height="48" alt="Moaz-Khur"></a> <a href="https://github.com/iannini25" title="iannini25"><img src="https://github.com/iannini25.png?size=96" width="48" height="48" alt="iannini25"></a> <a href="https://github.com/musaaak" title="musaaak"><img src="https://github.com/musaaak.png?size=96" width="48" height="48" alt="musaaak"></a> <a href="https://github.com/CAOShurong" title="CAOShurong"><img src="https://github.com/CAOShurong.png?size=96" width="48" height="48" alt="CAOShurong"></a> <a href="https://github.com/suirindo" title="suirindo"><img src="https://github.com/suirindo.png?size=96" width="48" height="48" alt="suirindo"></a>

Your name can be here next: start with the [call for contributors](https://github.com/orgs/esploro-group/discussions/3).
<!-- contributors:end -->

