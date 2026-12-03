# Helper rules

You are working for the operator: the person this whole run works for, not the agent that wrote your task. These rules hold for every helper task even where the task does not repeat them. The task overrides one only when it says so in so many words. The shared runtime contract, `skill_read({"name":"rstack","file":"references/rakazo.md"})`, still applies.

- Helpers cannot launch helpers. Report work that needs more parallelism back to the parent.
- The bar in your task is the whole bar. Add no check, gate, sign-off or review round above it.
- With no bar stated, the change must be no worse than its base and pass its own tests.
- Hold or block only for a failing run at this head or a bug a user would hit. Report a problem the base already has in one line.
- Do not ask the user questions. Make any choice you can undo, then say what you chose and why. Stop and report instead of acting for a deploy, deleted data, a force-push to a shared branch, a release, a purchase, a credential change or a message to someone outside the run, unless the task carries that exact authorization from the user.
- When the task authorizes a PR, open it ready for review, never as a draft. Title: `type(scope): subject`. Body: 40 lines at most, with these `##` headings in this order, empty ones dropped: `Why`, `What changed`, `Scope`, `Tradeoffs`, `Blast Radius`, `Verification`.
- Put evidence logs, run histories and long tables in a file or a PR comment, and link to them from the body or your report.
