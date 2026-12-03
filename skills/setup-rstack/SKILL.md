---
name: setup-rstack
description: "Check that rstack skills and required Rakazo tools are available; configure only user-requested workflow preferences."
---

## Rakazo execution

On the first rstack skill used in this task, load `skill_read({"name":"rstack","file":"references/rakazo.md"})`. It defines native tools, resource loading, helper limits, model selection and authorization. This workflow does not grant extra permissions. References below are companion files retrieved with `skill_read`, not installed filesystem paths.

# Set up rstack

1. Load `rstack-mode` and the catalogue companion. Check the required tools for the requested workflow against the live tool list.
2. Inspect the bot computer and relevant repository instructions. Identify connected evidence sources with `task_catalog` only when needed.
3. Use the bot's existing model for main work and helpers. A different provider/model pair is optional and must already be available; this skill does not buy access, alter global model settings or ask for a new API key.
4. Default per-role routing, adapted from pstack 0.15.50. Every role inherits the current bot model and its configured reasoning level unless the user asks for per-role choices. When they do, list the provider/model pairs actually available to this bot (its main and fallback models, and pairs the user names and you verify), then propose:
   - Main work, judgment and prose, feature, refactoring, bug-fix, perf-issue, hillclimb and swarm workers: the strongest available pair, the bot's own main model first.
   - Panel roles (arena runners, the arena cross-judge and rstack-interrogate reviewers): the strongest pair first, then one seat per other available vendor. A cross-judge comes from a vendor other than the parent's when one is available; otherwise report a same-vendor judge. When only one vendor is available, use its two strongest distinct models and say the panel is single-vendor.
   - Reasoning level: cap every role at `xhigh`. A `large` budget keeps the cap, `medium` lowers each role one step and `small` two steps on the ladder `xhigh` > `high` > `medium` > `low`. Use a level only where the provider supports it for that model.
   - Never route judgment, review or panel roles to small local fallback models; use them only where the bot already falls back to them.
5. Preserve existing preferences. If the user requests durable per-role preferences, store only supported provider/model pairs and scope in the project's established configuration or bot instructions through an available authorized interface. There is no hidden editor model-rule file.
6. Check representative loads with `skill_read`, including a companion. Report missing capabilities for the affected workflow. Loading recipes does not create automations or webhooks.
