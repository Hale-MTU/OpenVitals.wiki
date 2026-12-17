> **Status:** Current implemented behavior.
> **Audience:** Users and contributors.
> **Implementation:** `features/mindfulness`, `features/mindfulness/reminders`, `features/manualentry/mindfulness`, `data/repository/MindfulnessRepository.kt`.
> **Navigation:** `Screen.Metric`, mindfulness entry routes, widget `MINDFULNESS`, `ManualEntryWidgetId.MINDFULNESS`.
> **Related:** [Feature map](Feature-Map), [Manual entry of metrics](Manual-Entry-Of-Metrics), [Reminders](Reminders).

The mindfulness feature owns period-based meditation/mindfulness session details, goals, reminders, and links to manual session entry.

## What It Shows

Mindfulness can show:

- Total mindful minutes for the selected period.
- Daily session distribution.
- Goal progress.
- Previous-period comparison and baseline context.
- Session entry history.
- Sleep-adjacent context when enough sleep data is available.
- A Reminders row that says whether the reminder is on and opens it in Settings → Reminders.

## Detail Pattern

Mindfulness follows the canonical period-detail model:

- Day, week, month, and year ranges.
- Selected anchor date.
- Previous/next navigation and calendar selection.
- Pull to refresh.
- Period charts and selected-day session lists.
- Statistics, comparisons, confidence, and source labels.

OpenVitals-created mindfulness sessions can be edited or deleted when ownership can be verified. Records created by other apps remain read-only.

## Entry And Reminders

Manual mindfulness entry lives under `features/manualentry/mindfulness` and can save timed or manually entered sessions to Health Connect. Mindfulness reminders are local notifications controlled by app preferences and notification permission, and set in Settings → Reminders.

## Related Features

- [`manual-entry-metrics.md`](Manual-Entry-Of-Metrics): explicit Health Connect write flows.
- [`reminders.md`](Reminders): shared reminder behavior.

---
_Generated from [`docs/features/mindfulness.md`](https://github.com/Hale-MTU/OpenVitals/blob/main/docs/features/mindfulness.md). Edit it there; changes made here are overwritten._
