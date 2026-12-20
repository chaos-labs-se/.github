# Contributing

These working rules apply to the team, including owners and agents. We never
change `main` directly, nor these rules themselves.

## How we work

1. Create a branch from the latest `main` and make a small, focused change.
2. Run the relevant checks and open a pull request against `main`.
3. Describe the purpose, the change and what has been verified. Address review
   comments and failing checks.
4. Wait for required checks, for example the site's `site-check`.
5. Merge with squash. GitHub then deletes the branch automatically.

Reviews and questioning are welcome. Public repos technically require a PR for
`main`, even for admins, but currently 0 approvals are required. It is therefore
not a completed review or a quality guarantee. The requirement may be raised
later when the team's way of working justifies it.

## Commits, PRs and security

- Write clear commits and PR texts with purpose and relevant checks.
- Never put secrets, sensitive data or personal data in code, commits, issues,
  PRs, logs or actions.
- A human reviews the result and is listed as the author. AI attribution does
  not belong in commits, PRs or code comments.
- Only GitHub-owned actions are allowed. Keep actions permissions as minimal as
  possible and leave third-party actions out of our workflows.
- Report bugs with the issue form, without secrets or sensitive data.

## Technical protection and working rule

Public repos have technical main protection with PR, linear history and no
bypass exceptions. Squash is the only merge method. In private repos the same
PR flow applies as a working rule, since GitHub Free cannot enforce equivalent
protection technically there. A setting must never be described as stronger
than it is.

## Changing the rules

Propose changes to these rules in a separate PR against this repo. Explain why
the change is needed and how it affects the way of working. If a technical
setting is changed, update the documentation so that it describes the actual
state.
