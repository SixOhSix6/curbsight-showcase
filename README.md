# CurbSight

**The operating system for the home-services industry — from the first knock to the final invoice.**

[curbsight.io](https://curbsight.io) · [Book a 15-min demo](https://cal.com/curbsight/15min)

CurbSight scores and ranks every house in a contractor's territory *before the crew leaves the truck* — then carries the work all the way through: canvassing, crew routing, job management, and insurance recovery. One platform replacing the fragmented stack (SalesRabbit + AccuLynx + JobNimbus + routing tools) home-services teams duct-tape together today.

> ⚠️ Source is private — CurbSight is a live commercial product. This is a public showcase.

## See it
![Territory overview & scoring](screenshots/overview.png)
*Property intelligence — your territory scored, ranked, and mapped.*

![Tactical map — every pin is a scored lead](screenshots/map.png)
*Every amber pin is a scored lead, ranked before the crew leaves the truck.*

![Multi-truck operational routing](screenshots/dispatch.png)
*Operational dispatch — optimized multi-truck routes.*

## What it does
- **Property intelligence** — scores every property (roof age, value, storm history, owner-occupancy)
- **D2D canvassing** — knock tracking, streaks, leaderboards
- **Crew routing** — self-hosted optimization, no stop cap
- **Job management** — every deal from lead to close
- **Insurance recovery** — reclaim the line items adjusters miss
- **Multi-vertical** — roofing, bins, lawn, pest, solar

## Tech
React 19 · Vite · Supabase (PostgreSQL + Row-Level Security) · Vercel serverless · Stripe · self-hosted VROOM + OSRM routing (Railway) · Python data pipeline · Google Maps & Mapbox

## Architecture (high level)
- React/Vite SPA on Vercel; serverless functions for privileged ops (service-role key never touches the client)
- Supabase Postgres with Row-Level Security as the security layer — tenants only ever see their own territories
- A Python pipeline ingests + scores property & storm data into Postgres
- Route optimization runs on a self-hosted VROOM + OSRM stack — $0/request, no stop cap

---
Built solo by [Sol Zendejas-Smith](https://github.com/SixOhSix6) · [curbsight.io](https://curbsight.io)
