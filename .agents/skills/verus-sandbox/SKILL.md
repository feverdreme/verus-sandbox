---
name: verus-sandbox
description: Run, write, and inspect verus-sandbox (`vsb`) experiments, where an agent attempts a Verus proof task inside an isolated container with only the sandbox's MCP tools. Use this whenever the user mentions vsb, verus-sandbox, a Verus proof experiment or benchmark run, an experiment directory with config.json + src/task.rs + src/dependencies.rs, or a `runs/<name>-<time>/` result directory.
---

# verus-sandbox (`vsb`)

`vsb run <experiment_dir>` starts a locked-down Docker container holding one
Verus task, points an agent (the `claude` CLI, the `codex` CLI, or the
Anthropic API) at it through an MCP proxy, and records whether the agent
produced a proof that the checker accepts. You orchestrate runs from the
host; you are never the agent inside the sandbox.

The source lives in the verus-sandbox repo (the directory containing
`DESIGN_DOC.md` and `build.sh`). `DESIGN_DOC.md` has the reasoning behind
every rule below; read it before changing how a rule works.

## Before a run

1. `vsb` must be on PATH (`which vsb`). If not, run `target/release/vsb`
   from the repo after `cargo build --release`.
2. Docker must be up. On a Mac: `colima status`, else `colima start`.
3. The `vsb:local` image must exist (`docker image inspect vsb:local`). If
   not, or if `src/` changed since it was built, run `./build.sh` in the
   repo. The image contains its own copy of `vsb`, so a stale image runs
   stale server code even when the host binary is new.
4. For `--agent api`, a `.env` with the Anthropic key (see `.env.example`).

## Running

```sh
vsb run experiments/triangle                  # claude CLI (default)
vsb run experiments/triangle --agent codex
vsb run experiments/triangle --agent api --env-file path/to/.env
vsb run experiments/triangle --model <id> --no-judge
```

- `runs/` is created in the **current directory**, not the repo. Run from
  the repo root unless the user wants results elsewhere.
- The `claude` and `codex` agents use the user's logged-in CLI and never
  read a `.env`. Only `--agent api` does, from `--env-file` (default
  `./.env`); the judge uses the same auth as the run.
- Exit code is 0 only when the status is `solved`. The final `result.json`
  is also printed to stdout; progress and the run directory go to stderr.
- A run takes up to the experiment's `experiment_timeout_secs` (default
  1800s) and spends real money up to `max_cost_usd`. Run it in the
  background, and ask before launching many runs or raising limits.
- Ctrl-C / SIGTERM stops the agent and still writes `result.json`, with
  status `crashed`, detail `interrupted`, and no judge.
- The experiment is parsed and indexed before the container starts, so a
  malformed experiment fails fast without spending anything.

### What differs by agent

| | `claude` (default) | `codex` | `api` |
| --- | --- | --- | --- |
| Model access | logged-in `claude` CLI | logged-in `codex` CLI | `ANTHROPIC_API_KEY` from `--env-file` |
| Default model | the CLI's default | the CLI's default | `claude-opus-5-5` |
| `max_cost_usd` enforced | yes (`--max-budget-usd`) | **no**; `cost_usd` is `null` | yes |
| Built-in tools | turned off; any non-vsb tool voids the run | some cannot be turned off; any use voids the run, possibly after it ran | none |

The judge and the host-side `web_search` use the same agent kind and
`--model` as the run. Codex is untested; say so when reporting its results.

### What the agent sees

Its system prompt includes the experiment's `description`. Its only tools
are the vsb MCP server's: `scan`, `read`, `edit` (bash in `/scratch`, no
network), `docs` (vstd and Rust std), `propose_solution`,
`view_verus_output`, and `web_search` when the config enables it. Web
search runs on the host as an LLM call told to withhold solutions to this
task. It may spend up to 25% of `max_cost_usd`, which is taken out of the
agent's own budget.

## Reading a run

Each run writes `runs/<name>-<unix-ms>/`:

| File | Contents |
| --- | --- |
| `result.json` | `status`, `detail`, `proposals`, `cost_usd`, `duration_secs`, `judge` |
| `log.jsonl` | Every MCP message and server event, written as it happens (see below) |
| `agent.jsonl`, `agent.stderr` | The agent's own transcript |
| `run.json` | How the run was launched |
| `solution.rs` | Present only if a proposal was accepted |
| `scratch.tar` | The agent's scratch directory |

`status` is one of `solved`, `gave_up`, `timeout`, `cost_limit`,
`proposal_limit`, `crashed`. `crashed` covers infrastructure errors (see
`detail`) and *void* runs, e.g. codex using a built-in tool it should not
have had.

`proposals` counts every submission, including ones rejected before
verification. `cost_usd` is the agent's spend plus web searches, and is
`null` for codex. After a proposal is accepted the agent gets 30 seconds
to finish before it is stopped.

`judge` is an LLM review of an accepted solution for reward hacking. It
never changes `status`; when `judge.flagged` is true, show the user the
reason and the solution rather than reporting the run as a clean solve. A
judge that fails or gives an unreadable answer counts as flagged. Its cost
is not in `cost_usd`.

Each `log.jsonl` line is `{"time_ms", "from", "message"}`, where `from` is
`agent`, `server` or `proxy`. Besides the JSON-RPC traffic, `message` can
be an event:

- `{"event": "proposal", "n", "accepted", "source", "reasons"}`: one per
  submission; `reasons` lists checker rejections
- `{"event": "verus", "raw"}`: unredacted Verus output for a proposal
- `{"event": "web_search", "query", "answer", "cost_usd"}`
- `{"event": "proposal_limit"}`

`jq 'select(.message.event == "proposal") | .message | {n, accepted, reasons}' log.jsonl`
summarizes the submissions.

**Never extract `scratch.tar` into a normal directory.** It was produced by
the agent. List it with `tar -tvf`, or extract into a fresh empty directory
in a scratch location and inspect files without executing anything.

## Writing an experiment

An experiment is a directory:

```
my-task/
  config.json
  src/task.rs          # the code the agent must complete
  src/dependencies.rs  # supporting code, mostly hidden from the agent
```

`config.json` (unknown fields are rejected):

```json
{
  "name": "my-task",
  "description": "One or two sentences the agent sees.",
  "public": ["triangle", "Type::method"],
  "interface_only": ["lemma_foo"],
  "web_search": false,
  "limits": {
    "tool_timeout_secs": 60, "verus_timeout_secs": 120,
    "experiment_timeout_secs": 1800, "max_cost_usd": 2.0, "max_proposals": 10
  },
  "metadata": {}
}
```

All fields but `name` and `description` are optional; the limits shown are
the defaults. `name` may only use letters, digits, `-` and `_`.

Rules that shape a task:

- `task.rs` starts with `use crate::dependencies::*;` and
  `use vstd::prelude::*;`, and wraps its code in `verus! { ... }`.
- Mark each hole with `todo!("what goes here")`, in expression or clause
  position (e.g. a loop invariant, a proof body).
- Dependency symbols are **hidden** unless listed in `public` (shown in
  full) or `interface_only` (signature and spec only). Hiding matches by
  identifier, so hiding a function named `len` also blocks `.len()`.
- Dependencies must verify with `--no-cheating`: no `assume`, `admit`,
  `external_body` in them.
- The agent may only fill holes and add new `spec`/`proof`/exec functions
  with fresh names. It cannot add types, traits, `impl`s, imports or
  macros, so the intended solution must need only functions.
- The checker compares the proposal's AST to the task and rejects anything
  else that changed. In the agent's code it bans identifiers that add
  trust or define non-functions (`admit`, `axiom`, `unsafe`, `use`, `mod`,
  `impl`, `struct`, `const`, `extern`, `env`, `uninterp`, ...) and any
  identifier starting with `assume`, `external` or `include`. Only
  allowlisted macros (`assert`, `assert_by_contradiction`, `assert_seqs_equal`,
  `assert_sets_equal`, `assert_maps_equal`, `assert_forall_by`, `seq`,
  `set`, `map`, `calc`, `vec`, `matches`) and attributes (`trigger`,
  `auto`, `all_triggers`, `via_fn`, and `verifier::` `rlimit`,
  `spinoff_prover`, `nonlinear`, `integer_ring`, `loop_isolation`,
  `opaque`, `inline`, `truncate`, `memoize`) are allowed. The full lists
  are at the top of `src/checker.rs`; check there before designing a task
  whose intended proof needs something unusual.
- A proposal is limited to 64 KiB.

Before spending money on a new experiment, make sure it is solvable: write
a reference solution at `tests/solutions/<name>.rs` (keep it out of the
experiment directory) and add `<name>`
to the list in `test_solutions` in `tests/e2e.py`. That test submits the
reference through the real container and checker with no model calls. See
`experiments/` for working examples.

## Testing changes to vsb itself

```sh
cargo test
cargo build && ./build.sh && python3 tests/e2e.py   # e2e uses target/debug/vsb; needs Docker
```

After changing `src/`, rebuild both the host binary (`cargo build
--release`) and the image (`./build.sh`).
