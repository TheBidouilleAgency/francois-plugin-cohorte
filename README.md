# francois-plugin-cohorte

> **Retired (December 2026).** Francois now reads cohorte natively — specs, health, cost and the company flow —
> through cohorte's versioned `--json` outputs and `cohorte watch`; this extension is no longer needed.
> `--panel`, which it relies on, is deprecated in cohorte 4.3.0 (it still works, with a warning) and removed in
> cohorte 5.0. Uninstall it: `francois ext list` shows its id, then `francois ext remove <id>`. This repository is archived and kept for history.

A [Francois](https://github.com/antoine-gmnz/francois) extension that puts your
[cohorte](https://github.com/TheBidouilleAgency/cohorte) pipeline in the main pane: the spec
board, the doctor report, and what the last 30 days of agent work cost.

It is **one `extension.json` and no code** — the only thing Francois will load. It ships no
binary, contributes no JavaScript or CSS, and names no absolute path. Every panel is a `cohorte`
subcommand you can run yourself in a terminal, which is the whole point: you can read the three
commands in the consent dialog and know exactly what enabling it does.

| Panel | Primitive | Command |
| --- | --- | --- |
| **Cost — last 30 days** | stat-row | `cohorte metrics --days=30 --panel` |
| **Health** | key-value | `cohorte doctor --panel` |
| **Specs** | table | `cohorte specs --porcelain` |

They render in that order, and the order is the point: a project can have hundreds of specs,
and a table that long would push the health report and the cost below the fold.

The tab appears on any project with a **`PIPELINE.md`** at its root — i.e. one where
`/cohorte-init-pipeline` has run. Every panel is read-only; nothing here writes to your repo.

## Requirements

- Francois with extension support (the `extensions` / `extension-install` features)
- **`cohorte` on your `PATH`, version 2.5 or later**:

  ```sh
  npm i -g cohorte
  ```

  A Francois extension may only spawn a **bare binary name** resolved on `PATH` — never `npx`,
  never a shell, never an absolute path. So `npx cohorte` is not enough here, and the panels
  report `cohorte not found on PATH` until the global install exists. 2.5 is the version that
  added `cohorte specs`, `cohorte doctor` and the `--panel` payloads.

## Install

```sh
francois ext install TheBidouilleAgency/cohorte
```

or, from a local clone:

```sh
francois ext install ./francois-plugin-cohorte
```

Either way it lands in `~/.francois/extensions/cohorte/` — the id is the directory name, with
the `francois-plugin-` prefix stripped.

It arrives **disabled and runs nothing**, including its own detection. Open **Extensions**
(⌘K → `Extensions`), hit **Review & enable**, read the three commands, and enable. Editing
`extension.json` afterwards revokes that consent and flips it back to disabled — that is the
system working.

## What each panel shows

**Specs** — one row per `specs/*.md`, read from its frontmatter: feature id, status, branch,
title. The row's tone follows the status: `shipped` reads ok, `blocked` reads error,
`in-progress` / `in-review` read busy, and a status outside cohorte's vocabulary reads warn —
so a typo in a spec's frontmatter is visible from the tab rather than at the gate.

**Health** — one row per `/cohorte-doctor` check (core & pointer, profile, surfaces↔agents,
gate config, local artifacts, gate hook, retrieval, design system, isolation, workflows, specs).
A failing check carries its fix in the value, because a health report that says "broken" without
saying "run this" is half a report.

**Cost — last 30 days** — total spend, runs, subagents, and the priciest command, reconstructed
from Claude Code's own transcripts (`cohorte metrics`). Nothing to enable in the pipeline: it
reads runs that already happened.

## Limits you inherit

Francois runs every panel command out-of-process under fixed caps: no shell, scrubbed
environment, cwd pinned to the project root, 10 s timeout, 4 MiB of output, 4 concurrent at
most. All three commands here are well inside that — the slowest, `metrics`, is bounded by
`--days=30` precisely so a long history cannot walk into the timeout.

## Development

The manifest is the whole product. Validate a change by installing it and reading the consent
dialog; Francois refuses a malformed manifest whole, with a JSON pointer to the offending field,
and never partially loads one.

To point the panels at an unreleased cohorte, `npm link` in your cohorte checkout so the
`cohorte` on `PATH` is yours.
