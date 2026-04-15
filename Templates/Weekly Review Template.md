---
type: review
review_type: weekly
date: <% tp.date.now("YYYY-MM-DD") %>
week: <% tp.date.now("YYYY-[W]ww") %>
tags:
  - review
  - weekly
---

# Weekly Review — <% tp.date.now("YYYY-[W]ww") %>

## Active Goals Snapshot
```dataview
TABLE status, progress + "%" AS Progress, category, target_date AS "Target"
FROM "Goals/Active"
WHERE type = "goal"
SORT priority ASC
```

## What went well this week?
-

## What didn't go well?
-

## Key wins
-

## Adjustments for next week
-

## Goal Progress Updates
> Update the `progress` field in each active goal after reviewing.

