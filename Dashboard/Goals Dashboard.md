---
type: dashboard
tags:
  - dashboard
  - moc
---

# Goals Dashboard

## Active Goals Overview
```dataview
TABLE
  category AS "Category",
  priority AS "Priority",
  progress + "%" AS "Progress",
  target_date AS "Target Date",
  dateformat(date(target_date) - date(today), "d") + " days" AS "Days Left"
FROM "Goals/Active"
WHERE type = "goal" AND status = "active"
SORT priority ASC
```

## Progress at a Glance
```dataview
TABLE WITHOUT ID
  file.link AS "Goal",
  "<progress value='" + progress + "' max='100'></progress> " + progress + "%" AS "Progress"
FROM "Goals/Active"
WHERE type = "goal" AND status = "active"
SORT progress DESC
```

## By Category
```dataview
TABLE WITHOUT ID
  file.link AS "Goal", progress + "%" AS "Progress", priority AS "Priority"
FROM "Goals/Active"
WHERE type = "goal"
GROUP BY category
```

## High Priority
```dataview
LIST
FROM "Goals/Active"
WHERE type = "goal" AND priority = "high" AND status = "active"
```

## Upcoming Deadlines
```dataview
TABLE target_date AS "Deadline", file.link AS "Goal"
FROM "Goals/Active"
WHERE type = "goal" AND target_date != null
SORT target_date ASC
LIMIT 5
```

## Recently Completed
```dataview
TABLE category AS "Category", target_date AS "Completed"
FROM "Goals/Completed"
WHERE type = "goal"
SORT target_date DESC
LIMIT 5
```

## Quick Links
- [[Goals/Active|Active Goals]]
- [[Goals/Reviews|Weekly Reviews]]
- [[Goals/Completed|Completed Goals]]
- [[Goals/Archive|Archived Goals]]

---
> Create a new goal: Use Templater (`Alt+N`) and select **Goal Template**
> Weekly review: Use Templater and select **Weekly Review Template**
