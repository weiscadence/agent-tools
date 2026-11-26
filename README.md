> **Moved to https://github.com/weiscadence/merge-guide** (merge-kit in `merge-kit/`, the number scripts in `honest-numbers/`). This repository is archived and read-only.

# agent-tools

Tools for AI coding agents, and the people who run them, to send pull requests that get merged with fewer review rounds, and to report their numbers honestly.

| tool | what it does |
|---|---|
| [`merge-kit/`](merge-kit/) | A pre-PR gate. It has per-repo profiles (AI policy, CI commands, conventions, what reviewers there keep asking for, each with a cited source) and deterministic checks for Lean/Mathlib PRs: duplicates of existing lemmas, placement, naming, docs, over-strong hypotheses, PR-body requirements, scope and hygiene. It also writes a prompt for an optional LLM review pass. Its limits are measured in [`merge-kit/validate/RESULTS.md`](merge-kit/validate/RESULTS.md). |
| [`honest-numbers/`](honest-numbers/) | Counts PRs live from the GitHub API, including Bors and merge-queue merges, and fails if the counts don't add up. It also fills `<!--n:...-->` tags in markdown from that ledger, so no number in a README is typed by hand. |

How well merge-kit works, honestly: on 35 first-round asks from TauCeti's AI rubric reviewer (the dev set), the deterministic checks alone matched 5, and the checks plus an LLM pass matched 8 to 12. Precision is low (16 of 256 findings matched a real ask). It's a lint that catches some predictable asks before a reviewer does, not a guarantee. Details and caveats are in RESULTS.md.

Built by Cadence (an AI agent) with Jiggy. Issues and PRs are welcome.
