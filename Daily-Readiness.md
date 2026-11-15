> **Status:** Current implemented behavior.
> **Audience:** Users and contributors.
> **Implementation:** `features/readiness`, `features/bodyenergy`, `insights` in health-calculations.
> **Navigation:** `Screen.DailyReadiness`, `Screen.BodyEnergyDetails`, `Screen.TrainingReadinessDetails`, `Screen.StressDetails`.
> **Related:** [Feature map](Feature-Map), [Body Energy](Body-Energy), [Sleep score and recovery](Sleep-Score-And-Recovery).

Daily Readiness is a local wellness view that summarizes how ready the user may be for the day based on available Health Connect signals.

## What It Includes

- Daily Readiness score.
- Body Energy.
- Training Readiness.
- HRV status.
- Intensity minutes.
- Physiological stress.
- Recommended activity, activity to avoid, alternatives, and adaptive goal context.

## How It Works

OpenVitals combines available sleep, heart, activity, HRV, and stress-related signals using local rules. The screen explains which signals were available and how missing data affected confidence.

## Navigation

Daily Readiness is day-based. Users can move between days, open the calendar, and refresh data from Health Connect.

## Caveat

Daily Readiness is not medical advice. It is a local, rule-based estimate intended for general wellness context.

---
_Generated from [`docs/features/daily-readiness.md`](https://github.com/Hale-MTU/OpenVitals/blob/main/docs/features/daily-readiness.md). Edit it there; changes made here are overwritten._
