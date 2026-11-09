> **Status:** Current implemented behavior.
> **Audience:** Users and contributors.
> **Implementation:** `features/achievements`.
> **Navigation:** `Screen.Achievements`.
> **Related:** [Feature map](Feature-Map), [Dashboard](Health-Connect-Metrics-Dashboard).

Achievements turn long-term activity and wellness patterns into local badge progress.

## What Can Be Tracked

Implemented achievement categories include:

- Daily steps.
- Lifetime distance.
- Daily floors.
- Lifetime floors.

Planned categories include:

- Workouts.
- Hydration.
- Sleep.
- Mindfulness.

## Views

The achievement screen shows unlocked and locked badges, category filters, progress values, tracked days, best daily values, and lifetime totals where available for implemented categories.

## Data Model

Achievements are computed from Health Connect data and OpenVitals summaries. They are not manually edited and do not create Health Connect records.

---
_Generated from [`docs/features/achievements.md`](https://github.com/Hale-MTU/OpenVitals/blob/main/docs/features/achievements.md). Edit it there; changes made here are overwritten._
