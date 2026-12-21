OpenVitals is a local-first Android app for Health Connect data, activity logging, imports, and simple on-device insights. This index points to current implemented behavior. Proposal and future-work notes live in [Proposals](Proposals).

Use the [feature map](Feature-Map) when you need the route/widget/package mapping. The [root feature inventory](Feature-Inventory) remains the detailed checklist.

## Dashboard And App Experience

- [Health Connect metrics dashboard](Health-Connect-Metrics-Dashboard): summary widgets and focused metric detail entry points.
- [Non Health Connect metrics dashboard](Non-Health-Connect-Metrics-Dashboard): local derived views such as cardio load, readiness, Body Energy, and sleep recovery context.
- [Metric detail customization](Metric-Detail-Customization): reorder dashboard widgets, manual entry widgets, and metric detail sections.
- [Home screen widgets](Home-Screen-Widgets): Android launcher widgets for metric summaries, readiness, Body Energy, Today Vitals, and quick beverage logging.
- [Onboarding and permissions](Onboarding-And-Permissions): first-run Health Connect setup, permission categories, and privacy expectations.
- [Settings and preferences](Settings-And-Preferences): language, units, theme, body profile, goals, reminders, Health Connect access, imports, sensors, phone-to-phone sync, and diagnostics.
- [Privacy, support, and diagnostics](Privacy-Support-And-Diagnostics): local-first privacy model, diagnostics surfaces, support links, and health disclaimer.
- [Achievements](Achievements): local badge progress for supported wellness categories.

## Health Metrics

- [Activity metrics](Activity-Metrics): steps, distance, calories, active calories, floors, elevation, wheelchair pushes, workouts, and cardio-load context.
- [Sleep tracking](Sleep-Tracking): sleep period overview and sleep-session detail flow.
- [Sleep score and recovery](Sleep-Score-And-Recovery): sleep score, sleep efficiency, recovery details, and confidence.
- [Daily readiness](Daily-Readiness): Body Energy, Training Readiness, HRV status, stress context, and adaptive guidance.
- [Body Energy](Body-Energy): selected-day energy timeline, calibration, confidence, dashboard support, and widgets.
- [Heart and vitals](Heart-And-Vitals): heart rate, resting heart rate, HRV, blood pressure, SpO2, VO2 max, respiratory rate, body temperature, blood glucose, skin temperature, and Today Vitals.
- [Heart rate recovery](Heart-Rate-Recovery): the guided test, the marks, quality verdicts, and how effort is judged.
- [Running dynamics](Running-dynamics): a watch-recorded run's cadence, contact, impact, arm swing and balance as a card, each opening as a chart on a tap, and a guide to using them in training, with the research behind it.
- [Body metrics](Body-Metrics): weight, height, BMI, body fat, lean mass, BMR, bone mass, body water mass, and FFMI context.
- [Nutrition](Nutrition): calories in, protein, carbohydrates, fat, and selected nutrient totals.
- [Hydration](Hydration): hydration period detail, entry history, goals, and reminder controls.
- [Mindfulness](Mindfulness): mindfulness period detail, session history, goals, reminders, and manual-entry relationship.
- [Cycle tracking](Cycle-Tracking): supported Health Connect cycle records in dashboard and period detail views.
- [Medications](Medications): the medications a person takes, kept in the app: schedules, reminders, a dose log, a record in medical records, names from medicine registers, sync, a report section and a widget.
- [Medical records](Medical-Records): FHIR medical records in Health Connect, shown as received, with FHIR and Apple Health import and FHIR export.
- [Statistics](Statistics): period ranges, comparisons, baselines, confidence, and trends across detail screens.

## Logging, Import, And Recording

- [Manual entry of metrics](Manual-Entry-Of-Metrics): explicit user-entered records written back to Health Connect.
- [Beverage logging and caffeine](Beverage-Logging-And-Caffeine): drink logging with hydration, caffeine, presets, custom catalog choices, and selected nutrition defaults.
- [Food logging](Food-Logging): a food catalog the user builds, with a name, amount, category and nutrients per food, logged as nutrition records.
- [Recording of activity](Recording-Of-Activity): GPS and repetition-oriented activity recording before saving to Health Connect.
- [Activity and training plans](Activity-And-Training-Plans): planned workouts, activity setup defaults, favorite activities, repetitions, sets, and review flows.
- [Sensors through OpenWatch](Sensors-Through-OpenWatch): the heart rate, cadence, power, speed and foot pod readings a recording takes from the devices paired in OpenWatch.
- [GPX/KML/KMZ/TCX route import](GPX-KML-KMZ-TCX-Route-Import): route and indoor activity file import for review before saving.
- [FIT files import](FIT-Files-Import): Settings Data Importers support for FIT activity, course, and workout files.
- [CSV import](CSV-Import): mapped import of body measurements, vitals, steps and nutrition from a CSV file, and the app's own workout export read back one workout a row.
- [Health report export](Health-Report-Export): PDF report of selected metrics built from Health Connect, to share or save.
- [Sync with another phone](Sync-With-Another-Phone): copying Health Connect records between two phones over Bluetooth.
- [Backup](Backup): everything in one password-encrypted file, saved where you choose and restored from there.
- [Share with other apps](Share-With-Other-Apps): a read-only provider other apps query, one Android permission per data group.
- [Offline maps support](Offline-Maps-Support): PMTiles or Mapsforge packs for local activity maps.
- [Elevation correction](Elevation-Correction): imported routes take their altitude from SRTM tiles stored on the phone.
- [CoMaps navigation context](CoMaps-Navigation-Context): live CoMaps turn-by-turn guidance while recording GPS activities.
- [Apple Health import](Apple-Health-Import): supported Apple Health export records written into Health Connect.
- [Preloaded beverage nutrition reference](Preloaded-Beverage-Nutrition-Reference): imported caffeine beverage presets, nutrition families, common serving values, and source links.
- [Reminders](Reminders): local hydration and mindfulness reminders with Android notification handling.

---
_Generated from [`docs/features/README.md`](https://github.com/Hale-MTU/OpenVitals/blob/main/docs/features/README.md). Edit it there; changes made here are overwritten._
