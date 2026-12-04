# ADR 0001 — Native mobile apps (iOS + Android), replacing Flutter

- **Status:** accepted
- **Date:** 2026-12-04
- **Supersedes:** the earlier decision to build the responder app in Flutter (`apps/mobile`)

## Context

The responder mobile app was first built in **Flutter** (`apps/mobile`) — one Dart codebase
compiling to native iOS + Android — and reached a working prototype (alerts, mission room,
consent-gated live location, chat, tasks) verified end-to-end against the API.

The product owner has since required the apps to be **platform-native** for both Android and
iOS, in the strict sense: separate Swift and Kotlin codebases using the native UI toolkits.

## Decision

Build **two native apps**:

- **iOS** — Swift / SwiftUI (`apps/ios`).
- **Android** — Kotlin / Jetpack Compose (`apps/android`).

Both speak the same REST + WebSocket contract (`packages/shared/openapi.yaml`), with typed
clients generated per language in CI. The **Flutter app is reclassified as a reference
prototype**: frozen, kept for behavior reference and demos, and removed once the native apps
reach feature parity.

## Rationale

- **Explicit requirement** — the owner wants true platform-native apps.
- **Safety-critical device integration** — background location, foreground services (Android),
  precise-location and background-mode entitlements (iOS), push (APNs/FCM), and store privacy
  disclosures are first-class on each platform and easiest to get exactly right with native SDKs.
- **Platform fidelity & longevity** — native UX, full access to new OS APIs, no cross-platform
  abstraction lag — appropriate for a long-lived, scaling product (manual Phases 2–4).

## Consequences

**Costs / trade-offs (accepted):**
- Roughly **2× app effort** and **two skill sets** (Swift + Kotlin) vs. a single Flutter codebase.
- A **parity matrix** must be maintained so both apps stay behaviorally identical (see
  `docs/roadmap.md` §5).
- CI needs **macOS runners** for iOS builds in addition to Linux for Android.

**Mitigations:**
- The **contract-first** approach (generated clients from `openapi.yaml` + contract tests)
  keeps both apps and the web console in lockstep with the backend.
- The Flutter prototype de-risks product behavior: the native apps re-implement a known-good
  flow rather than discovering requirements.
- A thin shared "domain" layer per app over the generated client concentrates business logic
  and keeps the UI layers thin.

## Alternatives considered

- **Keep Flutter** — cheapest/fastest, already built, genuinely native-compiled; rejected
  because it is not platform-native in the required sense.
- **React Native / Kotlin Multiplatform** — one codebase with closer-to-native UI; rejected as
  still a cross-platform abstraction, which the requirement excludes.
