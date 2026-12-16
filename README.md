# sd-infra-copilot-base

The shared GitHub Copilot CLI rules for the Schools Digital infrastructure (SD infra) team. This repo holds instructions only. It does not hold facts about individual services or clusters. Those belong in the repo that owns them.

Copilot is an assistant. You keep full ownership of any code, configuration or command you commit or run. Treat everything it produces as untrusted code from an external contributor. See the DfE guidance on [using Copilot safely](https://technical-guidance.education.gov.uk/guides/github/copilot/) and [getting started](https://technical-guidance.education.gov.uk/guides/github/copilot-getting-started/).

## Who this is for

The main user is an infrastructure engineer who works across many repos. You always start Copilot in this repo, so the same rules apply whether the work is in a service repo, `teacher-services-cloud` or `terraform-modules`.

The trade-off: the rules are written for infra work (we do not change service application code). Per-repo context is not loaded by default. The rules point at the related repos instead, so Copilot only reads them when a task touches them.

## How it works

Copilot CLI loads `AGENTS.md` from the root of the repo you start it in. Start it here and these rules load. Copilot then works on your clones of other repos from here: it adds them with `/add-dir`, reads their own instructions, and runs `git` and `gh` inside them. PRs are raised in those repos, not here.

```
sd-infra-copilot-base/                  <- start Copilot here: team rules
  ├── /add-dir ~/repos/teacher-services-cloud
  └── /add-dir ~/repos/apply-for-teacher-training
```

## Setup

Do this once.

1. Install Copilot CLI and sign in with your DfE GitHub account. Copilot is the only approved AI coding tool when you are logged in with a DfE account.
2. Clone this repo and the repos you work on. They can be anywhere on your machine.
   ```shell
   git clone https://github.com/DFE-Digital/sd-infra-copilot-base.git
   ```
3. Start Copilot from the root of this repo. Trust the folder when asked.
   ```shell
   cd sd-infra-copilot-base
   copilot
   ```
4. Check it loaded. Run `/instructions` and check `AGENTS.md` is listed.
5. The first time you ask Copilot to work on another repo, it asks where your DFE-Digital repos are cloned. With your confirmation, it saves the path in `~/.copilot/copilot-instructions.md` (your personal file, not shared). It will not ask again.

To pick up rule changes, run `git pull` in your clone now and then.

## Things to know

- If you start Copilot anywhere else, these rules do not load.
- Copilot does not load instructions from folders added with `/add-dir`. The rules tell it to read the other repo's `AGENTS.md`, `CLAUDE.md` and `.github/copilot-instructions.md` itself.
- The rules are written instructions, not technical blocks.
- The rules follow the SD infra Copilot guidelines. If DfE policy changes and conflicts with them, confirm the change with the DfE Infrastructure Team Lead or Manager, then update [AGENTS.md](AGENTS.md) through a PR.

## Changing the rules

Raise a PR. Every PR needs a human peer review. Keep this repo public-safe: no vulnerabilities, unconfirmed security leads, secrets, credentials, account identifiers or notes on how individual services differ.
