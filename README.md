# RHYATE 🌿 | ريت
### Find your people. Match your rhythm.

A social platform that matches people into activity groups based on shared interests, compatible schedules, and commitment rhythms.

🔗 [Interactive Prototype] https://visionary-pika-cdeaf7.netlify.app/
· [App Preview] https://deft-fox-e87f73.netlify.app/

## 🎯 The core idea: rhythm-based matching

RHYATE’s matching engine finds existing, joinable **Seasons** that fit a member’s activity and commitment pattern.

- **Short Seasons:** matches the exact activity category and duration.
- **Long Seasons:** matches the exact category, duration, and cadence.
- Results include eligible public Seasons with available seats, ranked by time compatibility.
- The engine returns results as part of the creation flow.
- When a member joins, the backend revalidates the Season and reserves the seat atomically.
- Matching and Explorer use the same source of truth for Season availability.

## ⚡ What members can do

- Join Seasons
- Find compatible groups through automatic matching or Explorer.
- Share progress through Season tasks, conversations, and community posts.
- Build a personal **Space**, collect items, and use Tokens.
- Use the experience in Arabic or English, including RTL layouts.

## 🧠 Technical architecture

- **App:** Expo, React Native, TypeScript, and Expo Router.
- **API:** Cloudflare Workers.
- **Database:** Cloudflare D1 (SQLite).
- **Live Season state:** Cloudflare Durable Objects and WebSockets.
- **Authentication:** Firebase Authentication.
- **Matching integrity:** server-side eligibility checks and atomic seat reservation.
- **Trust and safety:** backend authorization, moderation pipeline, and protected Token ledger.
- **Najmah:** an on-device guide designed around WebLLM and Qwen3.

## 🎨 Product design

RHYATE combines a mobile-first product experience, a bilingual visual identity, detailed user flows, and an interactive prototype.

## 🚧 Project status

The final application is currently in development.
