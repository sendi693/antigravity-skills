---
name: no-comments
description: "Audit and remove redundant or misleading comments, fix accepted findings, and offer encodings for claimed constraints."
---

# No comments

Audit comments in the target diff, remove noise, fix accepted underlying issues, and encode real constraints in code or checks.

## Scope

Use the caller's files or diff. Otherwise use the current diff against the base branch, default `main`, including the working tree.

## Steps

1. Review comments in scope (or delegate to a subagent via `invoke_subagent` with `TypeName: "self"` and `Model: "pro"`). Classify each comment:
   - `MUST KILL`: restates what the code obviously does, narrates edits, or hides a correctness/safety suppression (`@ts-ignore`, `eslint-disable`) without justification.
   - `IMPORTANT`: flags a surprise, workaround, or non-obvious invariant in our code that should be reshaped or fixed rather than explained away.
   - `KEEP`: documents an external constraint we cannot change (hardware quirk, upstream bug, protocol spec) with concrete proof.
2. Inspect the findings and diff. Reject application-code edits made during comment-only review, scope escapes, and deletions of proven external-constraint comments. Before accepting thin `IMPORTANT` or `do not remove` kills or keeps, trace the symbol or apply the **why** skill on it.
3. Fix trivial accepted flags directly by deleting a dead path, dropping a parameter, or using the real API. If any fix needs a structural change, apply the **architect** skill once for the accepted set and surrounding code. Stop at the sketch, then implement in Step 4.
4. Implement the smallest root-cause fix in scope. Remove every named workaround. If the root cause is out of scope, land the smallest in-scope fix and report the rest open. Read `fix-root-causes` and `redesign-from-first-principles` in **engineering-principles** for guidance without widening the scope. Never bolt on symptom guards.
5. Constraint comments say `do not remove`, `do not change wording`, or `talk to X before changing`. Leave keeps about things we cannot change. Offer the cheapest in-scope type, runtime, test, or CI lint. Wait for interactive approval. Unattended and eval runs require caller pre-approval. If approved, encode then delete. Otherwise delete, report the constraint open, and sketch out-of-scope work.
6. Report the deletion count, restored comments, architect sketch, fixes, encoding offers, encodings, unenforced constraints, and other open work.
