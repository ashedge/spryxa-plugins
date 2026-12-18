---
description: Create a marketing mission from a goal, or review and move an existing one forward
argument-hint: "[goal, or mission name]"
disable-model-invocation: true
---

Follow the `driving-spryxa-outcomes` skill. Use the goal or mission the user supplied.

1. Make sure a project is active, then call `spryxa_list_missions`. If one
   already covers this goal, continue it instead of creating a duplicate.
2. With no request, summarize the active missions and the `next_step` of each
   from `spryxa_get_mission`, then ask which one to work on.
3. For a new goal, get a number and a date before creating the mission.
4. Take one step at a time, following the mission's `next_step`.

Never approve a plan, change a mission's phase, or start an agent team run
without the user's explicit yes to that action and its credit cost.
