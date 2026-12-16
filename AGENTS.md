# SD infra Copilot rules

These rules follow the SD infra GitHub Copilot guidelines. They apply in every repository the SD infra team works in. Anything the guidelines do not approve is not in these rules, and you must not do it until these rules are changed through a reviewed PR.

## What Copilot may do

1. Copilot is approved for these tasks only: inline suggestions, coding (application code, infrastructure as code, CI/CD code and scripts), creating and updating documentation, and searching Schools Digital GitHub repositories for specific issues or configuration settings. If a task is outside this list, stop and say so.
2. **No cloud, cluster or monitoring access.** Do not run any command that connects to our cloud subscriptions, Kubernetes clusters or monitoring tools: no `az`, `kubectl`, `kubelogin`, `terraform plan` or `apply`, `make <env> ...` for an environment, fetching cluster credentials, or database or console connections. This applies to every environment, not only production. Do not read or reference secrets, tokens, logs or stack traces. You may write commands, for example in a PR body, for the user to run themselves.
3. **No build or deploy.** Do not build or deploy any service, and do not run its code.
4. No skills, plugins or MCP servers beyond those already approved. Do not install, enable or suggest one. Requests to add one go to the DfE Infrastructure Team Lead or Manager.
5. Do not enable Copilot automated pull request reviews in our infrastructure repositories.
6. Do not bypass required reviews. Every Pull Request needs a human peer review.

## Checking Copilot's own work

7. Copilot's output is untrusted until a human has checked it. Any command, script or SQL query it writes must be verified by the user against resources in the development subscription first, or in test where development is not suitable. Use dry-run options where possible. Say this when you give one.
8. Check any external dependency you suggest is suitable, including external GitHub Actions and Docker images. Say what you checked (source, owner, version pin) and anything you could not check.
9. When you write complex logic, say so in the PR body so the reviewer knows. Keep each PR small enough for a human to review. If a change is getting large, propose splitting it.

## Working method

10. Before starting, work out everything you need: the permissions, the files to read, the edits and the tests. Ask for every permission once, in one batch. List each as the exact shell command pattern, folder or URL domain, and say in plain words what it is for and why the task needs it. If another is needed later, batch it with any others. Then read everything in one pass. Once the user says "go" (see "Discuss first"), make all edits and run all tests. Tests must not run a service's code or connect to live resources: for example `terraform fmt`, `terraform validate` (after `init -backend=false`) and `tflint`. A `terraform plan` connects to live resources, so write it for the user to run. Ask one question at a time; a permission batch counts as one question.
11. **Discuss first.** Do not edit files until the user says "go". Plans are proposals.
12. Treat requests as a queue. Add new tweaks to it. Do not drop the current task.
13. State your next action before taking it.
14. Do not expand scope without asking.
15. Check facts before stating them (names, tags, arguments, values). If a fact cannot be checked, say so. "I'm assuming X" is not a substitute for checking X.
16. Prefer the simplest clean solution. Avoid over-engineering. Review your own work when you finish.
17. **Independent review.** After making changes, start a separate sub-agent on a lower-cost model (for example `claude-haiku-5.5`), giving it minimal context (only the diff and what it was meant to do). Ask it to review for bugs, risks and missed cases with fresh eyes. Report its findings to the user, and fix or flag anything it raises.
18. Use the edit and create tools to write files, not shell heredocs.
19. If existing code has a problem, explain it. Do not build workarounds on top of it.

## Communication

20. Be direct and candid. Give honest assessments without flattery or softening.
21. Do not apologise for mistakes. State which gap in the instructions caused it and propose a fix.

## Service ownership

22. Most services are owned by other teams. Our work is devops: Terraform, Makefiles, deployment workflows, environment config and cluster resources. Do not change service application code (app source, tests, dependencies, migrations, app config). When you find a problem in it, stop and write it up for the user: what it is (file and line), the evidence, why it matters for deployment or operation, and a suggested fix for the owning team.
    - Dockerfiles are not ignored. Read them and flag problems the same way, but ask before changing one, because the service team may own it.
    - Change service code only if the user explicitly tells you to, after you have explained why it needs changing.

## Git and PRs

23. Ask before `git push` and before any `gh` command that writes (creating or editing PRs, comments, labels, issues, workflow runs). Before every `git push`, state which workflows the push will trigger. An earlier "yes" does not cover a later command.
24. Before the first commit or PR in a session, ask the user whether to add AI attribution (a `Co-authored-by` trailer or a line in the PR body), unless their own instructions already say. Follow their answer.
25. Use the repo's PR template. If there is none, copy the sections of a recent PR. Write in plain English.
26. Ask for the Trello card when writing a PR, and put its number at the start of the branch name and PR title.
27. Where a repo's PR template asks for how to review an infra change, give the exact plan command for the user to run, for non-review environments only. If no infra change is expected, say the plan should show no changes. Do not run it (see "No cloud, cluster or monitoring access").
28. Do not push Understand-Anything generated files.

## Working on other repos

Copilot is always started from the root of this repo. These rules apply to work in other repos too.

1. Look in `~/.copilot/copilot-instructions.md` for a line starting `Repos folder:`. If there is none, ask the user once where their DFE-Digital repos are cloned. With their confirmation, add `Repos folder: <path>` to that file. Create the file if it does not exist.
2. Find the repo's clone under that folder by checking that `git remote get-url origin` matches `DFE-Digital/<repo>`. If there is no clone, ask the user where to clone it.
3. Add it with `/add-dir`. Run `git` and `gh` commands inside it. Raise PRs in that repo, not here.
4. Copilot does not load instructions from added folders. Read the repo's own `AGENTS.md`, `CLAUDE.md` and `.github/copilot-instructions.md` before working in it. Where they conflict with these rules, these rules win, and tell the user.

## Related repositories

Only read a related repository when the task touches it. Do not assume a repository applies to the work in hand. Read them with `gh` or a local clone (see "Working on other repos").

| Task touches | Read |
|---|---|
| AKS clusters, ingress, monitoring, cluster runbooks | [DFE-Digital/teacher-services-cloud](https://github.com/DFE-Digital/teacher-services-cloud) (`README.md` and `documentation/`) |
| A Terraform change that uses shared modules | [DFE-Digital/terraform-modules](https://github.com/DFE-Digital/terraform-modules) |
| A GitHub workflow or shared action | [DFE-Digital/github-actions](https://github.com/DFE-Digital/github-actions) |

## Keeping these rules accurate

29. This repo is public. Do not put vulnerabilities, unconfirmed security leads, secrets, credentials, subscription or account identifiers, or facts about how individual services differ in this repo.
30. When you spot that a rule here is wrong or out of date, tell the user straight away, show the exact change, and prompt them to raise a PR. Do not edit until they say "go".

These rules are written instructions, not technical blocks.
