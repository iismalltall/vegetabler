# toBeStronger

A portable Codex workflow for reviewing technical work. It uses verifiable work records to capture technical decisions, validated outcomes, and reusable engineering practices. Daily reviews roll up into weekly archives and an annual record.

## Getting started

1. Open this project in Codex. The review rules live in `.agents/skills/technical-career-review`, and the workflow starts at `agent/daily-review.md`.
2. Copy `config/review.example.toml` to `config/review.local.toml`. Set your time zone, review focus, authorized sources, and archive locations. Relative paths resolve from the directory containing the configuration file.
3. In Codex, ask: “Read `agent/daily-review.md` and run one daily technical review using `config/review.local.toml`.” Check the evidence references and the files written.
4. To automate the review, create a daily Codex task that runs the same workflow. Set the project directory, time zone, and run time for that environment.

## How the archive works

- Weekly archives start on Monday. The week containing the first day of the month is week 1. A filename starts with the month and week, such as `m11w3-`. Reruns merge new evidence into the existing date section.
- The annual record groups entries by project and problem. New findings and validation results include dates and evidence references. Earlier evidence and open questions remain available.
- Each review lists the sources it could access. If an archive write fails, a subsequent run can retry the pending update.
- To continue on another machine, move your own archive and local configuration separately, then adjust the paths. The example configuration requires no credentials.
