---
title: Hunt Health
layout: default
---

# Hunt Health

<link rel="stylesheet" href="assets/walkthrough.css">

<p align="center">
  <img src="assets/hunt-health-logo.svg" alt="Hunt Health logo" width="170">
</p>

<p align="center">
  <strong>Know your stands. Track your sits. Make field decisions with better context.</strong>
</p>

<p align="center">
  <a href="README.md">Engineering overview</a> |
  <a href="https://youtu.be/2bKjatSm8b8">Watch the demo</a> |
  <a href="https://docs.google.com/presentation/d/1upWDbonxaYIPkegcAdXOaXrbEKFuFa2102kq0P2VXoU/edit?usp=sharing">View the presentation</a>
</p>

## The App

Hunt Health is an Android application for hunters who want a clearer view of stand activity across a season. It brings stand locations, sit records, and a simple stand-pressure signal into one field-ready experience.

Instead of relying on memory or scattered notes, a hunter can save a stand, see it on a map, review its history, add a sit when needed, and use the recent activity signal to decide whether the stand may be worth resting or rotating.

## Who It Is For

Hunt Health is for hunters who manage more than one stand and want a practical record of where they have been and how recently each location has been used. It is especially suited to hunters who spend time in areas with unreliable cell service and need their stand history available in the field.

The field problem is simple: stand rotation depends on memory, timing, and location context, yet those details are easy to lose across a long season. A paper note can record a sit, but it does not connect that history to a map, a specific stand, a current pressure signal, or an automatic entry event. Hunt Health brings those pieces together in one focused mobile workflow.

## The Field Problem

Without a shared record of recent use, it is easy to overuse a familiar stand or lose track of when a less-frequented location was last visited. Hunt Health helps reduce that guesswork by:

- Keeping saved stands visible on a map instead of buried in notes.
- Recording sits manually when the user wants full control.
- Supporting qualifying geofence entries as a background reminder of a visit.
- Turning recent sit history into a clear stand-health signal.
- Keeping the core history on the device, even when the network is not dependable.

## Current Status

Hunt Health is a feature-complete portfolio prototype. The primary stand-management and sit-tracking workflow is implemented and represented by the current screenshots below.

| Available in the app today | Planned for a future version |
| --- | --- |
| Map-based stand management | Weather, wind, and seasonal notes |
| Manual sit recording | Configurable health rules |
| Geofence-assisted sit logging | Optional cloud backup with explicit consent |
| Recent stand-health status | Reports and season exports |
| Sit-log sorting and filtering | Terrain, property, and access-route overlays |

The app is offline-first and does not depend on a Hunt Health account or custom server. Stand and sit records remain on the device.

## The Standout Feature: Hands-Free Sit Tracking

With the user's explicit permission, Hunt Health can reduce the need for manual sit tracking. Once a hunter saves a stand and enables the relevant Android location access, the app can monitor that saved area with geofencing. A qualifying entry can create a sit record automatically in the background, even when the main app screen is not open.

The feature is built around a simple promise: **the user owns the decision to enable it, and the app only uses location context to support the saved stands the user chose.**

Manual sit entry is still available for correcting history, adding a past visit, or using the app without background location access. It is the fallback, not the only way to keep a complete sit history.

### Privacy And Security Safeguards

- **Permission first:** Automatic sit assistance does not activate until the user grants Android location permission. The permission can be changed or revoked in device settings.
- **Stand-focused, not route-focused:** Hunt Health responds to qualifying entries around user-saved stands. It does not build a continuous trip or route history.
- **Local by design:** The prototype has no Hunt Health account system and no custom cloud backend. Stand and sit records remain on the device.
- **Duplicate-event guard:** Before saving a new automatic sit, the app checks for a recent entry to reduce false repeats caused by location jitter or movement near a stand.
- **Private handling:** The app keeps background geofence event handling private to the application.
- **Public-repo boundaries:** API keys, local configuration, source code, and real user data are excluded from this public portfolio repository.

![Hunt Health privacy and control model](assets/diagrams/privacy-and-control.svg)

## Core Experience

### See Stands In Context

The home screen is built around the map because location is central to the decision. Saved stands appear as markers, while the map offers a quick sense of where activity is concentrated.

### Add And Manage Stands

Hunt Health supports creating, renaming, managing, and removing saved stands. The add-stand workflow is map-centered: select the location, give the stand a meaningful name, and save it as a durable local record.

### Keep A Sit History

A sit can be added manually, which keeps the app useful when a user wants to capture a historical record or does not use automatic tracking. The sit log makes a growing history practical with search, filtering, sorting, and deletion controls.

### Get A Simple Stand-Pressure Signal

The stand screen summarizes saved stands and their activity. Hunt Health calculates a rolling health status from sits in the previous 10 days:

| Recent sits | Status | How to read it |
| --- | --- | --- |
| 0-3 | <code>GOOD</code> | Lower recent pressure |
| 4-6 | <code>OKAY</code> | Moderate recent pressure |
| 7 or more | <code>BAD</code> | Higher recent pressure |

The indicator is intentionally understandable. It helps with stand rotation decisions, but it does not claim to predict animal movement or hunting success.

## Screen Gallery

<section class="hunt-walkthrough">
  <div class="hunt-walkthrough__intro">
    <p class="hunt-walkthrough__eyebrow">THE FIELD WORKFLOW</p>
    <h3>From location to a better stand decision</h3>
    <p>Hunt Health is designed around the decisions a hunter makes before, during, and after a sit. The walkthrough below follows the app in the same order a user would use it in the field.</p>
  </div>

  <article class="hunt-walkthrough__step">
    <div class="hunt-walkthrough__copy">
      <p class="hunt-walkthrough__number">01 / ORIENT</p>
      <h3>Start with the map</h3>
      <p>The home screen makes saved stands visible in their spatial context. A hunter can scan the map, identify a familiar location, and open a stand for more detail without hunting through notes or lists.</p>
      <span class="hunt-walkthrough__tag">Map-first field context</span>
    </div>
    <div class="hunt-walkthrough__device">
      <img src="assets/screenshots/home-map.png" alt="Hunt Health home map with saved stand markers" loading="lazy">
    </div>
  </article>

  <article class="hunt-walkthrough__step hunt-walkthrough__step--reverse">
    <div class="hunt-walkthrough__copy">
      <p class="hunt-walkthrough__number">02 / SAVE</p>
      <h3>Create a stand where it matters</h3>
      <p>The add-stand screen combines a deliberate map pin with a meaningful stand name. Saving the record adds it to the local stand history and prepares it for map views and optional geofence assistance.</p>
      <span class="hunt-walkthrough__tag">Location-aware stand creation</span>
    </div>
    <div class="hunt-walkthrough__device">
      <img src="assets/screenshots/add-stand.png" alt="Hunt Health add stand screen with public location redaction" loading="lazy">
    </div>
  </article>

  <article class="hunt-walkthrough__step">
    <div class="hunt-walkthrough__copy">
      <p class="hunt-walkthrough__number">03 / ASSESS</p>
      <h3>Read recent stand pressure at a glance</h3>
      <p>The stand summary combines stand count, sit totals, average activity, and the current health signal. It gives the hunter a quick way to decide whether a location may be worth hunting, resting, or rotating.</p>
      <span class="hunt-walkthrough__tag">Explainable stand-health signal</span>
    </div>
    <div class="hunt-walkthrough__device">
      <img src="assets/screenshots/stand-summary.png" alt="Hunt Health stand summary with health status and public location redaction" loading="lazy">
    </div>
  </article>

  <article class="hunt-walkthrough__step hunt-walkthrough__step--reverse">
    <div class="hunt-walkthrough__copy">
      <p class="hunt-walkthrough__number">04 / REVIEW</p>
      <h3>Keep a sit history you can actually use</h3>
      <p>The sit log turns each visit into a reviewable record. Clear timestamps and deletion controls make it practical to correct history rather than carrying forward an inaccurate record.</p>
      <span class="hunt-walkthrough__tag">On-device visit history</span>
    </div>
    <div class="hunt-walkthrough__device">
      <img src="assets/screenshots/sit-log.png" alt="Hunt Health sit record log" loading="lazy">
    </div>
  </article>

  <article class="hunt-walkthrough__step">
    <div class="hunt-walkthrough__copy">
      <p class="hunt-walkthrough__number">05 / FOCUS</p>
      <h3>Narrow the history to the question at hand</h3>
      <p>Filtering by stand and date range makes a growing season history easier to scan. Instead of treating the log as a static list, hunters can focus on a specific place or a relevant period of time.</p>
      <span class="hunt-walkthrough__tag">Filter and review controls</span>
    </div>
    <div class="hunt-walkthrough__device">
      <img src="assets/screenshots/sit-log-filter.png" alt="Hunt Health sit log filter controls" loading="lazy">
    </div>
  </article>

  <article class="hunt-walkthrough__step hunt-walkthrough__step--reverse">
    <div class="hunt-walkthrough__copy">
      <p class="hunt-walkthrough__number">06 / COMPLETE</p>
      <h3>Fill in the record when automation is not enough</h3>
      <p>Manual sit entry remains available for a past visit, a correction, or any use case where background location assistance is not enabled. The app keeps automatic and manual records in the same history.</p>
      <span class="hunt-walkthrough__tag">Manual control when needed</span>
    </div>
    <div class="hunt-walkthrough__device">
      <img src="assets/screenshots/add-sit.png" alt="Hunt Health manual sit date picker" loading="lazy">
    </div>
  </article>

  <p class="hunt-walkthrough__note">The gallery uses demonstration records. Coordinate fields in public screenshots are redacted, and the public repository contains no real user field data.</p>
</section>

## End-To-End User Journeys

### Add A Stand

1. Open the add-stand screen from the bottom navigation.
2. Use the map to place a marker where the stand is located.
3. Enter a meaningful stand name and save the record.
4. Return to the map and stand summary with the new stand included in the local history.

### Record A Sit

1. Open the stand-management view and select the relevant stand.
2. Add a sit manually when recording a past visit or correcting history.
3. Choose the sit date and confirm the entry.
4. Hunt Health stores the record locally and refreshes sit totals and stand-health status.

When location permissions and geofence monitoring are enabled, a qualifying entry into a saved stand area can also support this workflow in the background.

### Review Stand Pressure

1. Open the stand summary to review saved stands and aggregate activity.
2. Select a stand to see its sit total and current health status.
3. Review the rolling 10-day pressure signal alongside sit history.
4. Use that context to decide whether to hunt, rest, or rotate the stand.

## Automatic Sit Assistance

For hunters who enable the relevant device permissions, saved stands can be monitored with Android geofencing. When the device qualifies as entering a saved stand area, Hunt Health can create a sit record in the background, so manual logging is not required for each qualifying visit.

The app treats geofencing as assistance rather than surveillance:

- It focuses on saved stand areas, not continuous route tracking.
- It uses entry events rather than broad location history.
- It uses safeguards to avoid repeated records from nearby movement or location jitter.
- It restores monitoring when appropriate after relevant device lifecycle events.

## Built For The Field

Hunting often happens where connectivity is inconsistent. Hunt Health stores stand and sit data locally with Room, keeping the central workflow available without a data connection. That design also avoids requiring a default cloud account for a location-sensitive app.

The user interface is designed around repeated field tasks: see the map, add a stand, review current stand health, and manage a sit history with minimal friction.

## How The App Flows

### Background Sit Assistance

![Background sit assistance flow](assets/diagrams/geofence-event-flow.svg)

The app can help log a sit after a qualifying stand entry, then refresh the local history and stand-health signal.

### Add A Stand

![Add stand workflow](assets/diagrams/add-stand-flow.png)

The workflow begins on the add-stand screen, uses available location context to help place a marker, saves a named stand, then refreshes the stand summary and map display.

### Manage An Existing Stand

![Manage stand workflow](assets/diagrams/edit-stand-management.png)

From the stand view, the user can rename a stand, add a sit manually, or remove a stand. Each completed action refreshes the related metrics and views.

## Technical Foundation

Hunt Health is built with Kotlin, Jetpack Compose, Material 3, Google Maps SDK for Android, Google Play Services Location, Android Geofencing, Room SQLite, Kotlin Flow, and MVVM-style ViewModel state management.

The app combines user-facing Compose screens with local data persistence and background Android components. The result is a workflow that remains useful when the main app screen is closed and when service is unavailable.

![Hunt Health stand-health model](assets/diagrams/stand-health-model.svg)

For deeper engineering notes, architecture, data-model design, and public-repository boundaries, visit the [README](README.md).

## Future Direction

The next iteration will build on the same offline-first and privacy-conscious foundation.

### Near-Term Improvements

- Add weather, wind, and seasonal notes to sit records.
- Let users tune stand-health thresholds for their property and hunting season.
- Add a user-controlled tracking preference so background sit assistance is always explicit.
- Improve stand and sit review with season summaries, reports, and exportable data.
- Continue refining the mobile experience through field feedback and usability testing.

### Longer-Term Direction

- Add optional, consent-based backup and restore.
- Add terrain, property-boundary, and access-route planning layers.
- Explore optional activity and duration context to distinguish a brief pass-through from a longer stay.
- Add optional app-level biometric protection for a lost-device scenario.

## Project Links

- [Watch the Hunt Health demo](https://youtu.be/2bKjatSm8b8)
- [View the project presentation](https://docs.google.com/presentation/d/1upWDbonxaYIPkegcAdXOaXrbEKFuFa2102kq0P2VXoU/edit?usp=sharing)
- [Read the engineering overview](README.md)
