# rstack

The full [pstack](https://github.com/cursor/plugins/tree/ee0b0d82edfc0b352f78943a4703b7866d0f98e6/pstack) engineering workflow package, adapted for Rakazo.

**65 skills:** all 59 upstream skills, both helper roles, three optional Benny automation recipes, and the `rstack` entry point. Includes coding, debugging, architecture, adversarial review, performance measurement, formal verification, technical writing and handoffs.

## Install in Rakazo

Open Rakazo's Skills manager and use its plugin import option with:

```text
https://github.com/TheBeachLab/rstack
```

Preview the package and install its skills. It uses the generic Agent Plugins manifest supported by Rakazo. No MCP connector or new model key is required. Avoid installing the original pstack alongside it: most workflow names intentionally stay the same and would collide.

Ask your bot: **“Use rstack to investigate this bug”**, **“Use rstack-help”**, or **“Use setup-rstack to check this environment.”** Names also work through `skill_read`; slash-command presentation depends on your client.

## What changed

- Helpers use Rakazo's native `run_subagent`, inherit the current bot model, run in batches of at most four and do not nest.
- History uses native `search_history` and `read_history`, respecting chat access.
- References load through `skill_read`, including workflows that the original importer skipped because they contained scripts.
- Scheduling and webhook recipes use Rakazo's interfaces. Installation creates no jobs, webhooks, bots or external messages.
- The original `interrogate` becomes `rstack-interrogate`, preserving Rakazo's built-in Interrogate. `poteto-mode`, `poteto-help`, `poteto-agent` and `setup-pstack` become `rstack-mode`, `rstack-help`, `rstack-agent` and `setup-rstack`.
- Editor model rules, transcript paths, background-agent flags and forced cleanup instructions are replaced with native workflows. Playbooks respect the user's authorization and the repository's integration rules.

The [catalogue](skills/rstack/references/catalogue.json) lists every skill and resource. [Upstream provenance](upstream.json) records the exact source revision and per-skill hashes.

## Optional helpers and prerequisites

Rakazo installs text instructions and references, not executable files. Statechart/TLC, decision logging and PR observation use **optional, pinned upstream helpers fetched when needed**. See the [helper instructions](skills/rstack/references/helpers.md). Formal checking needs a suitable TypeScript runtime and Java/TLC; diagram image rendering has an additional renderer dependency. A skill being installed does not mean these dependencies are installed or every workflow has been executed.

The native plan validator is available from a checkout of this repository:

```sh
python3 scripts/check_plan.py plan.json
```

Use the [plan example](skills/rstack-mode/references/plan.example.json) as the shape, replacing it with the actual task. The checker validates ordered dependencies, write scopes, verification and a stopping condition. It executes no plan steps.

Benny requires a configured source channel, tracker, safe test environment, control adapter and explicit permission for its external actions. Its recipes remain dormant until configured.

## Validation

```sh
python3 scripts/validate.py
python3 -m unittest discover -s tests
```

The validator checks complete coverage, names, companion references, importer size/type limits and known incompatible editor instructions. The package is also checked with Rakazo's native plugin parser and skill loader before release. These are compatibility checks, not a claim that all workflows have been exercised against every provider, application or connector.

## Release 1.1.0

Ports pstack 0.15.37 to 0.15.50: the new `reframe` skill, statechart Lean 4 proofs and native Windows/TLC line-end fixes, one-file `why`, `how`, `architect` and `reflect`, shorter principle and writing skills, shared helper rules in `rstack-mode` (`worker.md`), and per-role model routing in `setup-rstack` mapped to the provider/model pairs a Rakazo bot actually has, capped at `xhigh`.

## Attribution

Adapted from **pstack 0.15.50 by Lauren Tan**, pinned to [`ee0b0d8`](https://github.com/cursor/plugins/tree/ee0b0d82edfc0b352f78943a4703b7866d0f98e6/pstack). MIT licensed; the original copyright and licence are preserved. Adaptation by TheBeachLab. This is an independent project, not an official Cursor or Rakazo release.
