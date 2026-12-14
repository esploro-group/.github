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

<sub>Esploro publishes methodology and education. Nothing here is investment advice or a recommendation to buy or sell any security. See <a href="https://www.esploro.group/legal/">esploro.group/legal</a>.</sub>
