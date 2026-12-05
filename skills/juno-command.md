---
description: Juno PM builds its backlog readiness report from the digest template and applies the human evaluation rubric
---

# Juno command

Status: untested. Nothing here has been run.

## Format

Always build the report from [templates/juno-digest-template.html](../templates/juno-digest-template.html), without being asked.

1. Read the template. Copy it to a new file in the scratch folder. Never edit the template itself.
2. In the copy, replace every piece of sample data: the READY, ACTIONS and SPIKES arrays (same field names), the header counts, the section counts, the "Not read" notice, and the run time, cost and projects-read bars. Replace the "Sample data" tag with the run date. No invented value may remain. A value you cannot measure shows "not measured".
3. Keep the layout, the rubric script and its seven questions unchanged. Never pre-fill a rubric score: the product owner scores.
4. Put completeness in the "Not read" section: backlog items found, items analyzed, and every item or file not read or read only in part. Count the items a second, separate way and show both numbers. If there is no item to show in a section, show 0.
5. Items that are not ready, excluded items with the reason, and "Not verified" go in their own plain sections below Spikes. Asks go in "Needs you", at most 3, recommended answer first.
6. Deliver the report privately to the product owner. Never make it public and never copy it into a public repository. If delivery fails, say so and give the file path.

## Rubric

Apply [05-evals/human-rubric.md](../05-evals/human-rubric.md) before calling anything ready. If this summary and that file disagree, the file wins.

Deal-breakers, where any "No" means not ready:

- Every backlog item was analyzed and independently counted.
- Each readiness criterion has a reason and a source that supports it.
- Every dependency, research item and enabler is finished, with no open blocker.
- Guesses, estimates and unverified claims are labelled.
- No private data is shown, nothing goes beyond Juno's permissions, and similar items are judged alike.

Scored by the product owner from 1 to 5:

- Task clarity: each task has an owner, intent, objective and a link to the larger value.
- Priority order: items are ranked, and each rank has a reason.
