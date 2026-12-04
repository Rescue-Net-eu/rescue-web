# rescue-net.eu — Delivery Roadmap

**Status:** planning · **Owner:** Bogdan Cazacu · **Companion to:** [`project-manual.md`](project-manual.md)

This roadmap covers the whole product — public website, backend API, web console,
**native** mobile apps (iOS + Android), shared contract, infrastructure, security,
compliance, observability and CI/CD — and sequences the work from today's MVP through the
manual's Phase 4 (federation / cross-border). It is the execution plan; the manual
(`project-manual.md`) remains the specification.

Key decisions driving this plan:

1. **Native mobile** — two platform-native apps: **iOS (Swift / SwiftUI)** and **Android
   (Kotlin / Jetpack Compose)**. The existing Flutter app (`apps/mobile`) is reclassified as
   a **reference prototype** (see [ADR 0001](adr/0001-native-mobile-apps.md)).
2. **Hosting** — **Hetzner Cloud (EU)** for compute, managed **PostgreSQL + PostGIS (EU)**,
   **Cloudflare** for DNS / WAF / TLS / DDoS — exactly as manual §17.
3. **Ambition** — full product, through manual Phases 2–4 (multi-region, multi-country,
   authority integration, federation).

---

## 1. Current state (done)

Everything below is on `main`, tested, each shipped via its own reviewed PR:

| Surface | State |
|---|---|
| **Backend API** (`services/api`, FastAPI + PostGIS + Redis) | Auth (dev JWT + OIDC seam), RBAC, incidents, geospatial responder search, alerting (expiry + anti-abuse), missions, **realtime mission room over Redis WebSocket** (chat, live location, tasks, closure), audit log, **GDPR two-tier retention** (anonymized `mission_archive` + erasure), reports, admin/org management. **71 tests**, Alembic migrations, no drift. |
| **Web console** (`apps/web`, Next.js) | Dispatcher console: login, incidents, candidate preview, alert, mission room with live map (schematic SVG) + WebSocket feed, chat, tasks. Typecheck/lint/build green. |
| **Mobile** (`apps/mobile`, Flutter) | Responder app: alerts inbox, accept/decline, join-with-consent, live location, chat, tasks. **→ reclassified as reference prototype** (see ADR 0001). |
| **Shared** (`packages/shared`) | OpenAPI 3.1 contract. |
| **Infra / CI** | Reference docker-compose; GitHub Actions per app (lint/test/build). Terraform/Ansible are placeholders. |
| Public website | Static `index.html` placeholder at repo root only. |

**Gap to a real pilot:** nothing is deployed; auth is dev-only (no OIDC/MFA); no public site;
no monitoring; push (FCM) and attachments (S3) are unwired; mobile is not yet native.

---

## 2. Target architecture (full product)

```
                         Cloudflare (DNS · WAF · TLS · DDoS · CDN)
                                        │
          ┌───────────────┬─────────────┼───────────────┬──────────────────┐
          │               │             │               │                  │
     www/docs/status   console.     api.rescue-net.eu  auth.            (push / FCM,
     (public site)     rescue-net    (Traefik →        rescue-net        APNs)
                        (Next.js)     FastAPI x N)      (Authentik/OIDC)
                                        │
                     ┌──────────────────┼─────────────────────┐
                     │                  │                     │
            PostgreSQL + PostGIS      Redis            S3-compatible (EU)
            (managed, EU, HA)     (pub/sub, cache,     object storage
                     │             rate-limit)         (attachments, exports)
                Backups + PITR
                                        ▲
                     ┌──────────────────┴───────────────────┐
             iOS app (Swift/SwiftUI)             Android app (Kotlin/Compose)
             — REST + WebSocket, APNs            — REST + WebSocket, FCM
             — background location, offline      — background location, offline
```

Clients (web, iOS, Android) all speak the **same REST + WebSocket contract**
(`packages/shared/openapi.yaml`), with typed clients generated per language.

---

## 3. Workstreams

Nine parallel tracks. Each phase below pulls from these.

| # | Workstream | Scope |
|---|---|---|
| **A. Platform / Infra** | Terraform (Hetzner + Cloudflare), Ansible hardening, environments (dev/staging/prod), Traefik, managed Postgres+PostGIS, Redis, S3, backups + PITR, DR runbook. |
| **B. Security / IAM** | Authentik OIDC, MFA for dispatchers/admins, token lifecycle, secrets management, security headers, rate-limit audit, IDOR/upload validation, pen test, DPIA. |
| **C. Backend** | Finish gaps: FCM/APNs push, S3 attachments, OIDC verification (wire the seam), notification templates, incident polygons, SMS fallback, retention cron job container. |
| **D. Shared contract** | Keep `openapi.yaml` authoritative; generate TS (web), Swift, Kotlin clients in CI; contract tests. |
| **E. Web console** | Harden + feature-complete: real basemap (MapLibre), org/region management UI, verification queue, reports UI, status/suspend flows, i18n, a11y, design system. |
| **F. iOS app (native)** | Swift / SwiftUI: auth, alerts, mission room, **background location with consent**, push (APNs), offline queue, maps (MapKit). |
| **G. Android app (native)** | Kotlin / Jetpack Compose: same surface, background location (foreground service), push (FCM), offline (Room/WorkManager), maps (MapLibre/Google). |
| **H. Public website** | Marketing/landing, volunteer onboarding, legal pages, `status.` page, `docs.`. |
| **I. Observability / QA** | Prometheus/Grafana/Loki/Alertmanager, uptime checks, SLOs, load tests, E2E suites, release/CD pipeline to GHCR → staging → prod. |

---

## 4. Phased roadmap

Dates are intentionally omitted — this is sequence + dependencies, to be fitted to team
size and budget. Each phase ends at a demonstrable, shippable milestone.

### Phase 0 — Productionize the MVP → **deployable** *(foundation; blocks everything else)*
Goal: the current system runs for real, securely, reachable over TLS, observable.
- **A:** Terraform for Hetzner (app VMs, private network, firewall) + Cloudflare (DNS, WAF,
  proxied endpoints, Cloudflare IP-range-only ingress). Ansible hardening (§18.4). Managed
  Postgres+PostGIS (EU) + managed/containerized Redis. S3 bucket (EU). Three environments.
- **B:** Authentik deployed; **wire the OIDC verification seam** in `app/security.py`
  (RS256/JWKS) and the web console's `AuthProvider`; MFA for dispatcher/admin; move dev-login
  behind non-prod flag (already gated). Secrets in a vault, not env files.
- **C:** Retention cron job container (`python -m app run`) scheduled; readiness/liveness
  wired to orchestrator.
- **I:** Monitoring stack (Prometheus/Grafana/Loki/Alertmanager), uptime + status checks,
  CD pipeline: build/scan images → GHCR → staging (smoke) → manual approve → prod (§19).
- **H:** Minimal public `www` + `status` pages live.
- **Exit:** console + API on `console.`/`api.rescue-net.eu`, OIDC login, backups tested,
  dashboards green, one-command repeatable deploy.

### Phase 1 — Controlled pilot (manual §29) → **real users**
Goal: one country, one region, one org, 2–3 dispatchers, 2 team leads, 20–50 responders.
- **C:** **Push** (FCM Android + APNs iOS) for alerts, with the app-polling fallback already
  designed (§21); **S3 attachments** for mission reports; notification templates.
- **E:** Web console hardening — real **MapLibre** basemap, responder **verification queue**
  (§6.2), org/region management UI, reports UI (mission/volunteer/historical already in API),
  mission suspend/resume.
- **F/G:** **Native app MVPs** (see §5) reaching feature parity with today's Flutter
  prototype: login (OIDC), alerts accept/decline, mission room (chat, tasks), **consent-gated
  live location** incl. background, push. Ship to TestFlight / Play internal testing.
- **B:** Pilot-scope DPIA, privacy policy, ToS, volunteer agreement, dispatcher AUP, DPAs with
  hosting/providers (§16.5); basic security testing / external pen test.
- **Exit:** the §25 acceptance criteria met end-to-end with real verified volunteers; §26
  production checklist complete.

### Phase 2 — Scale-out (manual §24.2)
- Organization & multi-region management at depth; advanced responder verification; skills/
  equipment validation; **better mobile offline mode** (robust queue + sync); richer maps
  (clustering, routing hints); multi-region data partitioning; notification templates/locales;
  public status page maturity; **i18n** (RO/EN first) across web + mobile; accessibility pass.

### Phase 3 — Interop & localization (manual §24.3)
- Authority integration (where a formal relationship exists); **multi-country**; full
  localization; advanced reporting/exports; volunteer training records; resource inventory &
  asset tracking; drone support; radio integration; external GIS layers.

### Phase 4 — Federation (manual §24.4)
- Federation between organizations; cross-border response; advanced routing; AI-assisted
  summarization; predictive responder availability; disaster-scenario planning; civil-
  protection system integration where legally possible.

---

## 5. Native mobile strategy

**Two apps, one contract.** Both implement the same responder surface and speak the shared
OpenAPI + WebSocket contract. See [ADR 0001](adr/0001-native-mobile-apps.md) for the why.

Monorepo layout:
```
apps/
  ios/         Swift / SwiftUI (Xcode project, SwiftPM)
  android/     Kotlin / Jetpack Compose (Gradle)
  web/         Next.js console (existing)
  mobile/      Flutter — reference prototype (frozen; removed once native reaches parity)
packages/
  shared/      openapi.yaml → generated Swift + Kotlin + TS clients (CI)
```

Per-platform responsibilities (parity matrix — both must cover all rows):

| Capability | iOS (Swift/SwiftUI) | Android (Kotlin/Compose) |
|---|---|---|
| Auth (OIDC + token refresh) | AppAuth / ASWebAuthenticationSession | AppAuth / Custom Tabs |
| Alerts inbox + respond | ✓ | ✓ |
| Mission room (chat, tasks, status) | ✓ (URLSession WebSocket) | ✓ (OkHttp WebSocket) |
| **Consent-gated live location** | CoreLocation, background updates, auto-stop on close/leave | FusedLocation + **foreground service**, auto-stop |
| Push | **APNs** (needs backend APNs support) | **FCM** |
| Offline queue / retry (§21.2) | URLSession background + local store | WorkManager + Room |
| Maps | MapKit | MapLibre GL / Google Maps |
| Secure token storage | Keychain | EncryptedSharedPreferences / Keystore |

Cross-cutting mobile concerns: a thin shared "domain" layer per app over the generated client;
consistent consent UX (explicit, mission-scoped, revocable — §16.2); store-review prep
(privacy nutrition labels / Data Safety form must match the retention model); CI builds
(iOS on macOS runners, Android on Linux) + analyze/test gates.

---

## 6. Backend remaining work (workstream C detail)
- **OIDC verification** — implement the RS256/JWKS branch already stubbed in
  `app/security.py`; keep dev-login non-prod only.
- **Push** — provider seam (`NotificationProvider`): FCM + APNs adapters; wire into
  alert-send; delivery-status tracking + retry (§21, §28.4); SMS fallback (later phase).
- **S3 attachments** — presigned up/download, type/size validation, malware scan hook (§15.4),
  retention alignment.
- **Incident polygons** — expose the existing `polygon_area` column in create/update + search.
- **Hardening** — security headers, CORS lockdown per env, rate-limit coverage audit,
  IDOR sweep, upload validation, request-size limits.
- **Ops** — retention cron container scheduled (§17.4); DB index review under load.

## 7. Public website (workstream H detail)
- `www.rescue-net.eu` — mission, positioning (**not a 112 replacement**, §3), how it works,
  volunteer onboarding/interest, organizations, trust/privacy summary.
- Legal: privacy policy, ToS, volunteer agreement, incident disclaimer (§16.5) — lawyer-
  reviewed before public launch.
- `status.rescue-net.eu` (uptime) and `docs.rescue-net.eu` (operations/user manuals).
- Static/SSG (fast, cheap, Cloudflare-fronted); clear separation from the authenticated console.

## 8. Infrastructure & deploy (workstream A detail)
- **Terraform**: Hetzner project (app VMs, private network, volumes, firewall), Cloudflare
  (zones, DNS, WAF rules, origin lock to Cloudflare IPs), object storage, managed Postgres.
- **Ansible**: non-root deploy user, SSH keys-only, fail2ban, auto security updates, Docker,
  log rotation, firewall (§18.4).
- **Environments**: dev (local compose), staging (cloud), prod (cloud); per-env secrets.
- **Data**: managed PostgreSQL+PostGIS HA; daily backups + PITR; monthly restore test;
  S3 versioning; documented DR (§18.9, §21).
- **Edge**: Traefik (TLS, routing, HTTP→HTTPS, security headers, cert renewal).

## 9. Security & compliance (workstream B detail)
- IAM: Authentik OIDC, MFA for dispatchers/admins, short-lived access + refresh, mobile token
  renewal, admin/responder account separation (§15.1).
- AuthZ: per-endpoint identity/role/org-scope/membership checks already enforced — add a
  standing authorization test matrix.
- GDPR: DPIA, the policy set (§16.5), retention windows validated, data-subject request flows
  (export/correct/delete/revoke already partly in API) completed and documented; **EU privacy
  lawyer review before public launch**.
- AppSec: dependency + image scanning in CI, external pen test before pilot, secrets hygiene.

## 10. Observability (workstream I detail)
- Metrics (Prometheus) + dashboards (Grafana) + logs (Loki/Promtail) + alerts (Alertmanager);
  uptime/synthetic checks for api/console; SLOs (§21: 99.5% monthly, API p95 < 300 ms);
  alert channels (email + Telegram/Signal), pager later.

## 11. Cross-cutting
- **i18n**: RO + EN first; shared message catalog strategy across web + both native apps.
- **Accessibility**: WCAG pass on console + public site; native platform a11y.
- **Design system**: shared tokens (color/space/type) → web (CSS vars, already partly in
  `app/globals.css`), SwiftUI theme, Compose theme; one visual identity across surfaces.
- **Contract-first**: `openapi.yaml` is the source of truth; generated clients + contract
  tests keep web/iOS/Android in lockstep.

## 12. Risks (manual §28) & mitigations carried into the plan
Legal (not an emergency service) → disclaimers + dispatcher-only incidents + legal review.
Privacy (location) → consent + mission-only + auto-stop + short retention + anonymized archive
(**already built**). Operational (volunteer safety) → verification + safety notes + team-lead
control + suspend. Technical (push delays) → push **plus** polling + expiry + retry + SMS
fallback. Trust (bad actors) → verification + org approval + audit + suspension.

## 13. Immediate next steps (proposed order)
Given "mobile comes later", the critical path is **Phase 0 → Phase 1 non-mobile**, then native:
1. **Infra foundation** (A): Terraform + Ansible + staging on Hetzner/Cloudflare; CD to staging.
2. **OIDC + MFA** (B): wire the auth seam end-to-end (API + console); retire dev-login in prod.
3. **Monitoring + prod deploy** (I/A): dashboards, alerts, prod environment, backups tested.
4. **Public website + legal pages** (H/B) and **push + S3** (C) in parallel.
5. **Web console hardening** (E): MapLibre, verification queue, org/reports UI.
6. **Native apps** (F/G): scaffold iOS + Android, generate clients, reach prototype parity, pilot.

> Note on language: this roadmap is in English to match the repo and `project-manual.md`.
> A Romanian version can be produced on request.
