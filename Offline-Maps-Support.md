> **Status:** Current implemented behavior.
> **Audience:** Users and contributors.
> **Implementation:** `features/activity/maps`, `features/manualentry/activity/recording`, `features/settings`.
> **Navigation:** activity recording and route preview flows; settings import controls.
> **Related:** [Feature map](Feature-Map), [Add offline maps](Add-Offline-Maps), [GPX/KML/KMZ route import](GPX-KML-KMZ-TCX-Route-Import), [Elevation correction](Elevation-Correction).

Offline maps let activity routes render without app-level internet access.

For detailed download, import, and troubleshooting steps, see [Add offline maps](Add-Offline-Maps).

## Map Pack Import

Map packs are imported from Settings, or handed over by [OpenBridge](https://github.com/Hale-MTU/OpenBridge), which downloads Mapsforge maps and their elevation tiles on the phone (Settings, Activities, Offline maps, **Download with OpenBridge**). A hand-off is imported only after you confirm it, and a newer download of the same region replaces the older map. OpenVitals supports:

- PMTiles packs compatible with the app's offline map renderer.
- Mapsforge `.map` or `.maps` packs.

Large imports can continue in the background and show progress through a notification.

## Where Maps Are Used

Imported offline maps can be used for:

- Activity recording map views.
- Saved activity route previews.
- Imported route previews before saving.

The map view can recenter on the route or current recording position when available.

## Local Storage

Imported map packs stay local on the device. They are app support data, not Health Connect records. Removing an imported pack removes the local map source without deleting Health Connect activities.

---
_Generated from [`docs/features/offline-maps-support.md`](https://github.com/Hale-MTU/OpenVitals/blob/main/docs/features/offline-maps-support.md). Edit it there; changes made here are overwritten._
