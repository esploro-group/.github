# Contributing to Esploro projects

Thanks for your interest. This guide applies to every repository in the [esploro-group](https://github.com/esploro-group) organization that does not have its own CONTRIBUTING.md. If a repository has its own, that one takes precedence.

Esploro builds open-source tools for finance that has to be reproducible and auditable: a signal compiler, policy gates for AI agents, fixed-income and compliance tooling. You don't need to work in finance to contribute, and you don't need to write code either. Some of the most useful contributions come from people who know the domain:

- **Developers** (Rust, Python, Java, TypeScript): bugs, features, tests, CI and packaging.
- **Quants and data scientists**: test strategies, validation methods and benchmarks against real workflows.
- **Risk, compliance and legal practitioners**: check that a rule, control or mapping says what the regulation or framework actually says, and suggest test cases from real situations. File these as issues; they count as contributions and are credited the same way.
- **Researchers** (finance, ML, formal methods, students and academics): each project has open research questions, labelled `research`. A notebook, a benchmark, a short write-up or a prototype all count as contributions, and we're happy to support work that becomes a thesis chapter or a paper. Please credit the project and share what you find.
- **Technical writers**: install guides, tutorials and worked examples.
- **People who build with coding agents**: issues labelled `agent-ready` are written for you.

Want your contributions to count for your career? Read [Standing out as an Esploro contributor](STANDING-OUT.md): contributor teams, CVs, blog posts and profile READMEs.

## Pick an issue

All open work is on the public roadmap board: **https://github.com/orgs/esploro-group/projects/1**

Each item has a **Priority** (P0 is most urgent, P2 least) and a **Size**:

- **S**: under two hours
- **M**: about a day
- **L**: several days

Labels tell you how ready an issue is for outside help:

| label | meaning |
|---|---|
| `good first issue` | Small and self-contained. A good way to learn a codebase. |
| `help wanted` | The maintainers would welcome a contribution. |
| `research` | An open research question. A notebook, benchmark, write-up or prototype is a contribution. |
| `agent-ready` | The issue names the files involved and has clear "Done when" criteria, so a coding agent (or a person who likes a precise brief) can pick it up. |

Quick links: [open research questions](https://github.com/orgs/esploro-group/discussions/4) · [all good first issues](https://github.com/search?q=org%3Aesploro-group+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues) · [all agent-ready issues](https://github.com/search?q=org%3Aesploro-group+is%3Aissue+is%3Aopen+label%3Aagent-ready&type=issues)

Some issues are deliberately left without these labels. They usually need a decision from the maintainers or access to release credentials.

Before you start:

1. **Comment on the issue to claim it**, so nobody duplicates the work. If you go quiet for a couple of weeks, someone else may pick it up.
2. If the issue is unclear, or you want to take a different approach, ask in the issue first.
3. For larger changes or new features, open a discussion in the repository's **Ideas** category before writing code.

## Make the change

1. Fork the repository and create a branch from `main`, for example `fix/123-short-description`.
2. Read the repository's `AGENTS.md`. It lists the build, test, lint and format commands, the project layout, and anything you should not touch.
3. Keep the change focused on one issue. Separate refactors from behaviour changes.
4. Add or update tests for any behaviour change.
5. Run the same checks CI runs before you push. They are in `.github/workflows/` and summarised in `AGENTS.md`.

## Open a pull request

- Link the issue in the description (`Fixes #123`).
- Say what you changed, why, and how you tested it.
- Update docs when behaviour changes.
- Small PRs are reviewed faster than large ones.
- Don't change numbers in results, benchmarks or performance claims without a reproducible run to back them.

Every pull request gets a review from the maintainer, and we aim to give a first response within a few working days. Contributors are credited in release notes.

### Agent-assisted contributions

Pull requests written with the help of a coding agent are welcome. You are responsible for the change: read it, understand it, run the tests, and be ready to answer review questions about it. Mention in the PR that an agent helped.

## Credit, and getting hired

- Every merged pull request puts you on that project's contributor wall and the [org wall](https://github.com/esploro-group), and you are credited by GitHub handle in the release notes.
- An [`integration` issue](https://github.com/search?q=org%3Aesploro-group+is%3Aissue+is%3Aopen+label%3Aintegration&type=issues) credits you on the walls of both projects it connects, and a no-code [`listing` issue](https://github.com/search?q=org%3Aesploro-group+is%3Aissue+is%3Aopen+label%3Alisting&type=issues) credits you once the list merges your entry. See [ways to contribute](https://github.com/esploro-group/.github/blob/main/notes/contributing-paths.md).
- Once you have a merged contribution, a complete GitHub profile and your own profile picture, add yourself to **[Esploro talent](https://github.com/esploro-group/talent)**, the hub where organisations find people for the new era of financial work. Your page links your merged pull requests as proof of work.

Contributions stay volunteer. Esploro doesn't broker work or take fees; organisations contact you directly.

## Mentorship

If you'd like ongoing guidance while you contribute, see the [Open Source Mentorship Programme](https://github.com/orgs/esploro-group/discussions/1).

## Security issues

Please do **not** report security vulnerabilities in public issues or discussions. Use private vulnerability reporting instead: open the repository's **Security** tab and choose **Report a vulnerability**, or email hello@esploro.group. See [SECURITY.md](SECURITY.md).

## Questions

Ask in the repository's **Q&A** discussions, or in the [organization discussions](https://github.com/orgs/esploro-group/discussions) for anything that spans projects.

## Code of conduct

Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

By contributing, you agree that your contributions are licensed under the license of the repository you are contributing to.

## Not investment advice

Nothing in these projects, their issues or their discussions is investment advice. Please don't post views on specific securities.
