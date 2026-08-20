# CIVITRACK — Smart Geo-Tagged Civic Issue Tracker

**OmniHackathon National Hackathon 2026**
Domain 05: Smart Cities & Governance
Problem ID: Omni_SmartCity_2 — Citizen Reporting and Tracking of Civic Issues

**Team:** krittikak630
**Member:** Krittika Konga

---

## Problem

Civic issues like potholes, garbage, and broken streetlights are often reported but never tracked to resolution. Citizens have no way to see what happens after they file a complaint, and municipal staff lack structured, location-tagged data to prioritize repairs.

## Solution

Civitrack is a web platform — think "Swiggy for civic issues." A citizen snaps a photo of a problem, the app auto-captures GPS location and identifies the issue type using AI, and the complaint appears as a pin on a city map for municipal authorities to view, assign, and resolve with a "Proof of Work" photo.

### How it addresses the problem
- **Zero location guesswork** — exact map coordinates instead of vague text descriptions
- **Full transparency** — real-time status tracking (Pending → In Progress → Resolved)
- **Verified resolution** — tickets close only after a "fixed" photo is uploaded

### Innovation
- **AI auto-categorization** — no long forms; uploading a photo tags the issue automatically
- **Smart radius grouping** — reports of the same issue within 10 meters merge into one ticket instead of creating duplicates

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React.js + Tailwind CSS |
| Backend & Database | Firebase (Firestore + Storage) |
| Maps & Geolocation | Leaflet.js / OpenStreetMap |
| AI Engine | Google Gemini Vision API |

## Data Flow

1. Citizen opens the web app → takes a photo → device captures GPS coordinates
2. Photo sent to Gemini API → auto-tagged by category (e.g. "Pothole")
3. Report saved to Firebase with status `Pending`
4. Municipal admin dashboard shows a red pin on the city map → dispatches a worker
5. Worker uploads a "Fixed" photo → pin turns green → citizen is notified

## Feasibility

- 100% software-based — no hardware costs
- Zero API cost model — open-source maps + free-tier cloud services
- Rapid deployment — works instantly in any browser, no app store install needed

**Risk mitigation**
- Fake/unrelated photo uploads → AI Vision validates the photo actually shows a civic issue before ticket creation
- Duplicate reports → 10-meter radius spatial grouping merges them under one ticket ID

## Impact

- **Citizens** — a simple 5-second photo upload with accountable progress tracking
- **Municipalities** — replaces paper filings/phone complaints with a prioritized digital dashboard
- **Social** — cleaner roads, fewer pothole-related accidents, more civic trust
- **Economic** — saves inspection hours via crowdsourced monitoring
- **Environmental** — faster municipal waste clearing

## References

- OpenStreetMap Foundation spatial mapping standards — https://www.openstreetmap.org
- Google Gemini API documentation — https://ai.google.dev/docs
- Firebase Firestore documentation — https://firebase.google.com/docs/firestore
- Omnikon National Hackathon 2026 Problem Statement Book (Domain 05, Omni_SmartCity_2)

---

## Status

🚧 Prototype in progress for OmniHackathon National Hackathon 2026.
