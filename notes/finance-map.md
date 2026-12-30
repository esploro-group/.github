# How the projects fit a financial firm

Each Esploro project does one job that a regulated financial firm already has, and they are built to work together. Below are three kinds of firm, from the first conversation or idea to the record a supervisor checks, with the tool that does each step. Two things are the same in all three: [mpl](https://github.com/esploro-group/mpl) sits in the agent traffic at every step, and [lexcore](https://github.com/esploro-group/lexcore) and [regllm](https://github.com/esploro-group/regllm) are the rules underneath.

## An investment fund

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/esploro-group/.github/main/profile/assets/map/fund-dark.png"><img src="https://raw.githubusercontent.com/esploro-group/.github/main/profile/assets/map/fund-light.png" alt="An investment fund: research (sigc, autoxgb), portfolio and trading (shadowdesk, bondfoundry), risk and hedging (eventindex), operations (closegate), oversight (regulus, carveout, regulog, voicegate)."></picture>

Ideas are tested in [sigc](https://github.com/esploro-group/sigc), which can't see future prices, and in [autoxgb](https://github.com/esploro-group/autoxgb) models with sealed holdouts. On the desk, an agent proposes trades and a fixed risk gate decides ([shadowdesk](https://github.com/esploro-group/shadowdesk)); bonds are priced and FIX orders checked in [bondfoundry](https://github.com/esploro-group/bondfoundry). [eventindex](https://github.com/esploro-group/eventindex) measures exposure to events and proposes hedges, which go through sign-off in [closegate](https://github.com/esploro-group/closegate) alongside reconciliation and close. For oversight, [carveout](https://github.com/esploro-group/carveout) answers "is this allowed?" with the clause, [regulog](https://github.com/esploro-group/regulog) records why each action was allowed, [regulus](https://github.com/esploro-group/regulus) packages that as evidence, and [voicegate](https://github.com/esploro-group/voicegate) keeps recorded calls and their transcripts.

## A bank

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/esploro-group/.github/main/profile/assets/map/bank-dark.png"><img src="https://raw.githubusercontent.com/esploro-group/.github/main/profile/assets/map/bank-light.png" alt="A bank: markets (bondfoundry, voicegate), treasury (eventindex), lending and models (autoxgb), finance (closegate), compliance (regulus, carveout, regulog)."></picture>

In markets, [bondfoundry](https://github.com/esploro-group/bondfoundry) prices bonds, measures risk and checks order flow, and [voicegate](https://github.com/esploro-group/voicegate) records trader calls inside the bank's own cloud account. Treasury uses [eventindex](https://github.com/esploro-group/eventindex) for event-risk exposure and hedges. Credit models are built with [autoxgb](https://github.com/esploro-group/autoxgb), with model cards that [regulus](https://github.com/esploro-group/regulus) reads into its model inventory, where the bank sets each risk tier. Finance closes the books through [closegate](https://github.com/esploro-group/closegate), which keeps duties separate and asks a person to sign off above materiality. The second line uses [carveout](https://github.com/esploro-group/carveout), [regulog](https://github.com/esploro-group/regulog) and [regulus](https://github.com/esploro-group/regulus) to check agent actions against the rules and keep evidence that can be re-run.

## A wealth and financial advice firm

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/esploro-group/.github/main/profile/assets/map/wealth-dark.png"><img src="https://raw.githubusercontent.com/esploro-group/.github/main/profile/assets/map/wealth-light.png" alt="A wealth and financial advice firm: client meeting (voicegate), suitability (carveout), proposal (sigc, autoxgb), sign-off (closegate), advice file (regulog, regulus)."></picture>

The client conversation is recorded and transcribed in the firm's own cloud with [voicegate](https://github.com/esploro-group/voicegate). Before advice goes out, [carveout](https://github.com/esploro-group/carveout) checks whether it is allowed for this client and cites the rule. The research behind a proposal comes from [sigc](https://github.com/esploro-group/sigc) and [autoxgb](https://github.com/esploro-group/autoxgb). A second person approves it in [closegate](https://github.com/esploro-group/closegate). The advice file is a [regulog](https://github.com/esploro-group/regulog) record of why, which [regulus](https://github.com/esploro-group/regulus) keeps as evidence, with personal data redacted.

---

Want to help connect them? Each [integration issue](https://github.com/search?q=org%3Aesploro-group+is%3Aissue+is%3Aopen+label%3Aintegration&type=issues) wires one project into another. Nothing here is investment, legal or compliance advice.
