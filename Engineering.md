These docs describe how the app is built and how new work should fit into the current architecture.

- [Architecture](Architecture): current single-module architecture, feature boundaries, period detail pattern, and data-access rules.
- [Development](Development): local build, verification tasks, the translation gate and its current state, CI, and release.
- [Feature playbook](Feature-Playbook): checklist for adding or extending a metric feature.
- [Translations](Translations): Codeberg Translate setup, translation policy, and validation checks.
- [Design system](Design-system-conformance): how the app's tokens map onto the OpenVitals design system, the two deliberate Material 3 deviations, why the metric accents are an accessibility floor rather than a palette, and the reduced-motion contract. Read it before changing a colour, a radius, or an animation duration.
- [Code analysis](Code-Analysis): architecture and implementation review material.
- [Test parity](Flutter-Kotlin-test-parity-matrix): case-level Flutter ↔ Kotlin test comparison from the back-migration, with the outstanding portable gaps and the behavior divergences that no test can close. Check it before assuming a scenario is untested, and update the relevant row when you close a gap.

For user-facing behavior, start with [App guide](App-Guide) and [Features](Features).

---
_Generated from [`docs/engineering/README.md`](https://github.com/Hale-MTU/OpenVitals/blob/main/docs/engineering/README.md). Edit it there; changes made here are overwritten._
