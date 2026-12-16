# Standing out as an Esploro contributor

A merged pull request is good. A merged pull request that people can find, that you can explain in an interview, and that led to the next piece of work is much better. This guide is about the second kind. None of it is required: contribute however suits you. If you want your open-source work here to count for your career, this is what works.

## 1. Make your work easy to find

- **Star the projects you work on or use.** Starred repos show on your profile and tell visitors what you care about. Stars also help other people find the projects, which brings in more contributors and reviewers for your own work.
- **Work from a fork.** Your fork of `esploro-group/<project>` appears on your profile. It's also the normal way to open a pull request.
- **Follow [@esploro-group](https://github.com/esploro-group).** New projects, roadmap items and good first issues appear in your feed first.
- **Follow the people you work with.** Every project README has a contributor wall. Follow the people whose code you've reviewed, or who reviewed yours. They are your network in this field, and the ones who will remember your name.

Do these things because they're true: star what you'd recommend, and follow people you've actually worked with. Mass-starring and follow-for-follow get noticed for the wrong reasons.

## 2. Be visible in the conversation, not only in the diff

The contributors people remember are the ones who help in the open.

- **Reply on issues.** Reproduce a bug someone reported, confirm a fix works, or point to the line of code that answers a question.
- **Review other people's pull requests.** You don't need to be a maintainer. A careful review that catches one real problem is worth more than a drive-by approval.
- **Answer in Q&A discussions.** If you solved something last week, someone is stuck on it this week.
- **Weigh in on RFCs.** Each project has open design questions in its Ideas discussions. Practitioner views (quant, risk, compliance, accounting) count as much as engineering ones.
- **Take a `domain-review` issue** if you work in finance. These ask you to check a rule or calculation against the regulation or market practice, and most need no code.
- **Take a `research` issue** if you're a student or researcher. A notebook, benchmark or write-up counts as a contribution.

Keep comments specific. "I'd like to work on this" plus a two-line plan gets you assigned. "+1" doesn't help anyone.

## 3. Join a contributor team

Each project has a contributor team (for example `sigc-contributors`) with triage access. Members can label, assign and close issues, and they are asked to review pull requests in their area.

We invite people who have:

- had several pull requests merged in that project, and
- helped other people: reviews, answers in discussions, issue triage.

There's no fixed number. If you think you're ready, say so in that project's General discussions. Being invited puts you in the GitHub organisation, and your profile shows the Esploro badge.

## 4. Put it on your CV

Open-source work is evidence an employer can click on. Make that easy for them.

- **Link the merged PRs, not just the repo.** A recruiter won't dig through a commit history.
- **Name the domain and the outcome,** not only the language. For example:
  - *Implemented the RSI operator in sigc, an open-source Rust backtesting engine for quantitative signals, validated against TA-Lib (link to PR).*
  - *Made the configuration of bondfoundry, an open-source fixed-income platform, fail closed: an unknown environment name is now rejected at startup instead of falling back to defaults (link to PR).*
- **Count reviews and domain work.** "Reviewed 6 pull requests on a model-risk toolkit" is a real line.
- Add the projects to LinkedIn under **Projects** or **Volunteering**, with the same links.

## 5. Write about what you built

One short post about a real problem you solved is worth more than a long list of PRs. Good topics:

- the bug you found and how you proved the fix;
- what a regulation or market convention actually says, and how you encoded it;
- a benchmark or research result from a `research` issue;
- what you learned on your first open-source finance contribution.

Post it wherever you write (your blog, dev.to, Medium, LinkedIn or Hashnode), then share the link in the project's **Show and tell** discussions. We read every one, and we link good posts from the project.

Keep the facts right: link the PR, and don't present early-stage or draft features as production systems.

## 6. Let a coding agent update your profile README

Your GitHub profile README (`<your-username>/<your-username>`) is the first thing people see. A coding agent such as Claude Code, Codex, Cursor or Copilot can update it in a few minutes. Paste something like this:

> Look at my GitHub activity with the `gh` CLI: my merged pull requests and reviews in the esploro-group organisation and my other recent open-source work. Then update the README in my `<username>/<username>` profile repo. Add an "Open source" section listing each project I've contributed to, with a one-line description, links to my merged PRs and what each one changed, in plain language. Keep my existing content, don't invent anything I didn't do, and show me the diff before committing.

Check the result before you push. You're responsible for what it claims.

## 7. A few things to avoid

- **Claiming several issues at once.** Take one, finish it, then take the next. Good first issues are kept for newcomers. If you've already had a few merged, pick `help wanted` or `roadmap` work instead.
- **Opening a PR for an issue that isn't assigned to you.** Comment first and wait to be assigned.
- **Posting unreviewed AI output.** Use coding agents as much as you like, but read, run and understand what you submit. Reviewers can tell.

## Where to start

- Roadmap board: https://github.com/orgs/esploro-group/projects/1
- Call for contributors: https://github.com/orgs/esploro-group/discussions/3
- Introduce yourself: https://github.com/orgs/esploro-group/discussions/2
- Open research questions: https://github.com/orgs/esploro-group/discussions/4
