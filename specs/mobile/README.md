# Nivano Care Mobile App Specification

## Overview

This directory contains the complete mobile application specification for the **Nurse / Healthcare Worker** experience. The mobile app is the primary interface for nurses to onboard, discover shifts, check in/out, and manage timesheets.

## Document Index

| Document | Description |
|----------|-------------|
| [01-app-architecture.md](./01-app-architecture.md) | App structure, navigation, and technical stack |
| [02-screen-inventory.md](./02-screen-inventory.md) | Complete screen listing with hierarchy |
| [03-auth-screens.md](./03-auth-screens.md) | Registration, login, password recovery |
| [04-onboarding-screens.md](./04-onboarding-screens.md) | Profile setup & credential upload flow |
| [05-home-dashboard.md](./05-home-dashboard.md) | Main dashboard and navigation hub |
| [06-shift-discovery.md](./06-shift-discovery.md) | Shift browsing, filtering, and application |
| [07-shift-lifecycle.md](./07-shift-lifecycle.md) | Active shift check-in/out and verification |
| [08-timesheets.md](./08-timesheets.md) | Timesheet submission and history |
| [09-compliance-alerts.md](./09-compliance-alerts.md) | Credential expiry notifications and renewal |
| [10-profile-management.md](./10-profile-management.md) | Profile editing, availability, documents |
| [11-notifications.md](./11-notifications.md) | Push notification system and in-app alerts |
| [12-screen-flows.md](./12-screen-flows.md) | End-to-end scenario flows (all paths) |

## Target Platform

- **iOS** (iPhone 12+ form factor baseline)
- **Android** (API 26+ / Material Design 3)
- **Framework**: React Native (shared codebase)

## Design Principles

1. **Two-Tap Philosophy** — Critical actions (check-in, check-out, apply) require maximum 2 taps
2. **Compliance-First** — Blocked states are explicit and guide the nurse to resolution
3. **Shift-Centric** — The app revolves around the shift lifecycle as the core unit of work
4. **Offline-Aware** — Graceful degradation when connectivity is intermittent in facilities
