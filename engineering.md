---
title: Hunt Health Engineering Overview
layout: default
---

# Hunt Health

<p align="center">
  <img src="assets/hunt-health-logo.svg" alt="Hunt Health logo" width="160">
</p>

<p align="center">
  <strong>Native Android application for managing hunting stands, sit history, and stand pressure.</strong>
</p>

<p align="center">
  <a href="https://barberna.github.io/HuntHealth/">App showcase</a> |
  <a href="https://youtu.be/2bKjatSm8b8">Demo video</a> |
  <a href="https://docs.google.com/presentation/d/1upWDbonxaYIPkegcAdXOaXrbEKFuFa2102kq0P2VXoU/edit?usp=sharing">Presentation slides</a>
</p>

## Engineering Summary

Hunt Health is an offline-first Android project built around a practical field problem: hunters need a dependable way to manage stand locations, understand recent stand pressure, and retain sit history when connectivity is unreliable.

The application combines a Compose-first mobile UI, Google Maps, Android location context, background geofencing, and Room persistence. The result is a map-centered workflow that can record a visit manually or help log a qualifying stand entry in the background.

## Current Status

**Stage:** feature-complete portfolio prototype.

The current build supports stand creation and management, a map view, manual and geofence-assisted sit tracking, sit-log filtering and sorting, rolling stand-health status, and on-device persistence. It is not marketed as a production release and does not use a custom backend or an account system.

| Delivered | Next direction |
| --- | --- |
| Map-based stand management | Weather and wind context |
| Local stand and sit history | User-configurable health thresholds |
| Background geofence-assisted logging | Optional consent-based backup |
| Stand health based on recent activity | Season summaries and exportable reports |
| Sit-log search, sorting, filtering, and deletion | Terrain and property planning overlays |

## Standout Feature: Hands-Free Sit Logging

Hunt Health is designed so sit tracking does not have to become another field chore. After a user explicitly grants the appropriate Android location permissions, saved stands can be monitored with Android geofencing. When the device qualifies as entering one of those saved stand areas, the app can add a sit record in the background and refresh that stand's recent-use status.

That means the normal workflow can be hands-free: no start-and-stop trip tracking, no need to remember to create every sit manually, and no requirement to keep the main app screen open. Manual sit entry remains available for historical records, corrections, or users who prefer not to enable background location access.

### Privacy And Security Guardrails

- **Explicit permission:** Background sit assistance is unavailable until the user grants Android location permission. The user can change that decision in device settings.
- **Focused monitoring:** The feature monitors entry events around stands the user saved. It is not a continuous route-history or location-sharing product.
- **On-device records:** Hunt Health has no account system or custom backend. Its stand and sit database remains on the device.
- **Duplicate protection:** A short duplicate-entry safeguard helps prevent repeated sit records from location jitter or movement near a stand boundary.
- **Private app handling:** Background events are handled by the application itself rather than exposing the feature as a public receiver.
- **Credential hygiene:** Map credentials and local configuration are kept out of this public repository.

![Hunt Health privacy and control model](assets/diagrams/privacy-and-control.svg)

## Application At A Glance

<p align="center">
  <img src="assets/screenshots/home-map.png" alt="Hunt Health home map showing saved stands" width="220">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="assets/screenshots/sit-log.png" alt="Hunt Health sit-record history" width="220">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="assets/screenshots/add-sit.png" alt="Hunt Health manual sit date picker" width="220">
</p>

The images show updated application screens using demonstration records. The public repository contains no source code, credentials, or user field data.

## Key Engineering Work

### Map And Location Context

- Google Maps provides the primary workspace for viewing and creating saved stands.
- Location-aware camera behavior gives the user useful map context without making continuous route tracking the product.
- The add-stand flow supports a deliberate pin placement and a user-provided stand name.

### Background Geofencing

- Saved stands are synchronized to Android geofences when permissions and stand data are available.
- A qualifying entry can create a sit record even when the main app screen is not open.
- Duplicate-entry safeguards reduce repeated records caused by nearby movement or location jitter.
- Monitoring can be restored after relevant device restart and unlock events.

### Local Data And State

- Room persistence keeps stands and sit records on the device for offline availability.
- A ViewModel-managed state layer coordinates UI updates, sorting, filtering, metrics, health recalculation, and geofence synchronization.
- Stand and sit records remain related so history, metrics, and status can be updated consistently.

### Explainable Stand Health

The app uses a transparent rolling 10-day rule to represent recent stand pressure:

| Recent sits | Status | Meaning |
| --- | --- | --- |
| 0-3 | <code>GOOD</code> | Lower recent pressure |
| 4-6 | <code>OKAY</code> | Moderate recent pressure |
| 7 or more | <code>BAD</code> | Higher recent pressure |

This is a decision aid for stand rotation, not a prediction engine.

## Engineering Diagrams

### System Architecture

![Hunt Health system architecture](assets/diagrams/system-architecture.svg)

This diagram shows how the Compose user interface, application state, local Room data, Android services, background event handling, and monitoring recovery work together without requiring a custom backend.

### Background Visit Flow

![Hunt Health background visit flow](assets/diagrams/geofence-event-flow.svg)

The event flow explains the high-level path from a saved stand to a qualifying entry event, a duplicate check, an on-device sit record, and a refreshed health status.

### Stand Health Model

![Hunt Health stand health model](assets/diagrams/stand-health-model.svg)

### Location Context

![Hunt Health location context flow](assets/diagrams/location-context.svg)

### Add Stand Workflow

![Add stand management flow](assets/diagrams/add-stand-flow.png)

The workflow captures the main user journey from opening the add-stand screen through location context, naming, saving, and the refresh of stand metrics and map markers.

### Data Model Design

![Hunt Health data model](assets/diagrams/data-model.png)

The current prototype centers on stand and sit records. The WeatherInfo portion of this design is a planned extension for future field context, not a claim that weather data is currently collected.

### Stand Management Workflow

![Edit stand management flow](assets/diagrams/edit-stand-management.png)

This process diagram documents the management paths for editing a stand name, adding a sit manually, and deleting a stand while refreshing the related UI state.

## Technology

| Area | Tools |
| --- | --- |
| Language | Kotlin |
| UI | Jetpack Compose, Material 3 |
| Maps | Google Maps SDK for Android, Maps Compose |
| Location | Google Play Services Location and Android Geofencing |
| Storage | Room SQLite and Kotlin Flow |
| Architecture | MVVM-style ViewModel state management |
| Build | Gradle Kotlin DSL, KSP, Secrets Gradle Plugin |

## Public Repository Scope

This is a documentation-first portfolio repository for GitHub, GitHub Pages, and resume review. It intentionally excludes:

- Application source code and implementation-specific configuration.
- API keys, signing material, local properties, generated files, and build artifacts.
- Exact user coordinates, real hunting location data, and personal records.
- Internal background-processing and security implementation details.

See the [app showcase](./) for the visual feature tour and project roadmap.
