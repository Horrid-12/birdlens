# Proposal: BirdLens Mobile App

**Status:** Proposal for maintainer review — no implementation started
**Type:** Feature proposal from a contributor
**Author note:** This document is meant to align on scope, stack, and ownership before any code is written. Decisions marked _(maintainer decision)_ need your input.

---

## 1. Summary

BirdLens currently runs as a Flask web app (`app.py`): a user uploads a bird photo, the OSEA pipeline (SSD MobileNet detector + ResNet34 classifier, `osea_model.py`) identifies the species, and the server enriches the result with eBird, iNaturalist, and Wikipedia data.

This proposal adds a **thin mobile client** that reuses the existing backend unchanged:

- `POST /identify` — multipart image upload + `region` → identification result
- `GET /nearby?region=IN-MH` — notable recent sightings for a region

Inference stays on the server. The mobile app is a camera/gallery front-end plus a nicer result/nearby experience — no model porting, no new ML code.

## 2. Goals (v1)

1. Identify a bird from a photo taken with the phone camera or picked from the gallery.
2. Show the same result depth as the web app: species + confidence, top-5 candidates, taxonomy, Wikipedia summary, iNat stats, eBird link, recent sightings in region.
3. Handle the three existing identification states distinctly: `identified`, `not_a_bird`, `unable_to_identify`.
4. Show notable regional sightings (existing `/nearby`).
5. **GPS auto-region:** resolve the user's location to an eBird region code on-device, with the current manual region list as fallback.
6. Distribute as a sideloadable Android APK for personal/testing use (no store publishing in v1).

## 3. Non-goals (v1)

- On-device inference / offline mode (models stay server-side; app requires connectivity).
- Accounts, sync, push notifications, analytics.
- Persistent history database (at most an in-session recent list).
- iOS release (see §7 — distribution cost).
- Any change to model behaviour, confidence thresholds (`osea_confidence.py`), or existing web API contracts.

## 4. Proposed approach

```
┌──────────────┐   POST /identify (multipart, image+region)   ┌──────────────────┐
│  Mobile app  │ ───────────────────────────────────────────▶ │  Flask (app.py)  │
│  (thin       │   GET /nearby?region=…                       │  OSEA ONNX model │
│   client)    │ ◀─────────────────────────────────────────── │  eBird/iNat/Wiki │
└──────────────┘        JSON (existing contracts)             └──────────────────┘
        ▲
        │ GPS → region code resolved on-device
        │ (coordinates never leave the phone)
```

Key design points:

- **Client-side image prep before upload:** resize longest side to ≤1024px (matches the detector cap in `osea_model.py`) and re-encode to JPEG. This shrinks 20 MB uploads to well under 1 MB, normalises HEIC photos from Android galleries, and strips EXIF location tags. Server limits/validation are unchanged.
- **GPS → region:** reverse-geocode on-device → map state/admin-area to eBird codes for currently supported regions (IN-MH, IN, IN-DL, IN-KA, IN-TN, IN-GJ), falling back to `IN` (All India) plus the existing manual picker (incl. US/US-NY/GB/AU regions). Location permission denials degrade to manual selection — the app must remain fully usable without location.
- **Camera:** system camera via the platform image picker for v1 (no custom viewfinder). Preview + retake before submitting.
- **Generous client timeout** (90–120s) with cancel/retry: inference plus possible cold start on free hosting makes this necessary.
- **`EBIRD_API_KEY` never ships in the app.** It stays a server env var, as today.

## 5. Platform & stack — _(maintainer decision)_

Constraint: this is a student contributor project with no budget, so anything requiring paid developer programs is out for v1.

| Option | Verdict |
|---|---|
| **Expo / React Native (TypeScript)** | Recommended starting point: reuses web JS experience, managed camera/location/image modules, one codebase if iOS is ever wanted |
| Flutter | Viable alternative; Dart learning cost, no advantage at 3 screens |
| Native Kotlin | Best Android-only APIs, but duplicates work if iOS is ever added |
| PWA (installable web) | Cheapest fallback if a native app proves too heavy; browser camera/GPS is less consistent |
| iOS (any stack) | Deferred: distribution requires Apple Developer Program ($99/year). Android sideloading an APK is free |

**Ask:** which stack would you prefer, and should the app live in this repo under `mobile/` or in a separate repo? My recommendation is `mobile/` alongside the existing backend, developed on a feature branch with small PRs per phase.

## 6. Backend prerequisites — _(maintainer decision)_

Minimal, non-breaking:

1. **Public HTTPS deployment of the existing Flask app.** Phones cannot reach a laptop's `127.0.0.1`. Hosting choice/cost is yours to approve — free tiers are constrained: each Gunicorn worker loads its own copy of the ONNX models (see README memory note), so the deployment must run **1 worker** with a request timeout above worst-case inference time. Free-tier RAM/sleep behaviour needs a spike test before committing.
2. **Optional:** a `GET /health` endpoint (model loaded + version) so the app can show "server waking up, retrying" instead of an opaque failure on cold start.
3. **No changes** to `/identify` or `/nearby` request/response shapes. Mobile development will consume saved fixture responses (one per identification state) so UI work doesn't depend on the model running.

Note: a public URL lets anyone call inference and burn CPU. Fine for a friends/testing phase; rate limiting should be added before any wider/public release.

## 7. Distribution & ownership — _(maintainer decision)_

- v1: signed Android APK shared directly (e.g. GitHub Release or file share) for friends/testing. Testers will see the standard "install from unknown sources" warning; the PR can include a short install note.
- **Release signing keystore and hosting accounts should be owned by the maintainer**, not the contributor, so the app can be updated independent of any one contributor. Contributor supplies code/builds; maintainer holds credentials.
- Store publishing deferred: Google Play is a one-time $25 plus a privacy policy and data-safety declaration (photos are sent to the server; location stays on-device). Revisit only if there's demand.

## 8. Phased plan (each phase gated on review)

### Phase 0 — Decisions & spikes (≈1 day)
- Maintainer decisions: stack, repo placement, hosting target.
- Spike: skeleton app identifying one photo against the deployed backend from a phone on cellular data.
- **Gate:** latency/memory on chosen free host within acceptable limits; otherwise re-pick hosting before proceeding.

### Phase 1 — Backend deployment prep (1–2 days)
- Deploy Flask over HTTPS with 1 worker; set `EBIRD_API_KEY` in host env.
- Add `/health` if approved; freeze API fixtures for the 3 identification states.

### Phase 2 — MVP client, gallery flow (2–3 days)
- 3 screens: Identify (pick image → preview → submit → progress), Result (all enrichment sections + 3-state handling), Nearby (notable sightings, pull-to-refresh).
- Image resize/compress before upload; timeout/retry/error mapping (400/413/415/500/network).

### Phase 3 — Camera + GPS (2–3 days)
- Camera capture + retake; runtime permission flows with rationale; denied-permission fallbacks.
- GPS auto-region with manual override; cache last region locally.

### Phase 4 — Polish & testing (1–2 days)
- Signed release APK; install instructions.
- Physical-device testing (emulators not sufficient for camera/GPS): HEIC photo, large photo, weak network, server cold start, airplane mode (clear "needs connection" message), location denied.
- UI tests against mocked fixtures for all 3 states.

**Rough total:** 7–12 focused days, realistically 2–3 weeks part-time.

## 9. Risks & open questions for the maintainer

1. **Hosting:** who pays/hosts long-term, and is a free tier's RAM/sleep acceptable, or is there an existing deployment to reuse?
2. **Stack & repo placement** (§5).
3. **API stability:** is `osea-integration` branch work going to change `/identify` shape soon? Coordinating timing avoids rework.
4. **Audience:** is Android-only acceptable for v1, or are there iOS users to support (budget implications in §5)?
5. **Abuse:** acceptable to expose inference publicly during testing, or add rate limiting/auth up front?
6. **Release ownership:** keystore/hosting under maintainer accounts (§7).

## 10. What I'm asking for

1. Feedback on this proposal — especially §5–§7 decisions.
2. Approval to proceed phase-by-phase, opening small PRs (backend prep → client skeleton → camera/GPS → polish), each reviewable independently.
3. No implementation will touch model code, confidence thresholds, or existing API contracts without prior discussion.

Happy to adjust scope: a PWA version (§5) or an Android-native version are both workable if preferred — the backend work in Phase 1 is needed either way.
