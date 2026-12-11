<div align="center">
  <img src="design/brand/logo-symbol.svg" alt="RHYATE logo" width="92" />
  <h1>RHYATE · ريت</h1>
  <p><strong>Find your people. Match your rhythm.</strong></p>
  <p>A social platform concept for building activity circles around shared interests, compatible schedules, and commitment rhythms.</p>
  <p>
    <a href="Rhyate_Prototype.html"><strong>Explore the interactive prototype</strong></a>
    ·
    <a href="Rhyate.html">Brand identity</a>
    ·
    <a href="design/README.md">Product screens & design system</a>
  </p>
</div>

---

## The idea

RHYATE helps people turn personal interests into shared experiences. Members discover or create **Seasons**—small activity circles matched around what they want to do, when they are available, and how they prefer to stay committed.

### How it works

1. Choose an activity and a Short or Long Season.
2. Set the timing and commitment details that fit your routine.
3. Find compatible people through matching or explore open Seasons.
4. Take part together, share progress, and keep the rhythm going.

## Product experience

- **Short Seasons** for shared activities with a defined start time.
- **Long Seasons** for recurring goals and progress over several days.
- **Matching and Explorer** to find a group by activity, timing, and availability.
- **Community features** including Season conversations, posts, profiles, and reactions.
- **Space**: a personal, customisable cosmic space connected to each member's profile.
- **English and Arabic** with right-to-left support for Arabic.

## Product and visual design

The repository brings together the product brief, approved user flows, screen designs, interaction prototype, and visual identity. The design direction pairs a warm retro-pastel interface with a separate dark cosmic Space, supported by a bilingual component and colour system.

- [Open the click-through product prototype](Rhyate_Prototype.html)
- [Browse the 14 product screens](design/screens/)
- [Read the design system guide](design/design-system/README.md)
- [View the brand hub](Rhyate.html)
- [Explore logos, app icon, and category icons](design/brand/)
- [Review the product requirements](RHYATE_PRD.md)

## Technology direction

| Area | Technology |
| --- | --- |
| App | Expo, React Native, TypeScript, Expo Router |
| Web | React Native Web, exported from the shared app |
| API and server logic | Cloudflare Workers and Durable Objects |
| Data | Cloudflare D1 |
| Shared rules and types | TypeScript workspace package |

## Repository structure

```text
app/          Expo application and web entry point
backend/      Worker API, deployment configuration, and database migrations
shared/       Shared TypeScript types and product rules
design/       Screen designs, visual system, and brand assets
docs/         Product requirements, flows, architecture, and reviews
tests/        Shared logic tests
```

## Run the prototype

Clone the repository, then open `Rhyate_Prototype.html` in a browser to explore the main product flow. The screen references and brand hub are also standalone HTML files inside the repository.

## Run the project checks

The JavaScript workspace uses Node.js and npm:

```bash
npm install
npm run check
```

## Project

**RHYATE (ريت)** — Rhythm + Mate. Designed as a mobile-first experience for people who want to build consistent habits and enjoy activities together.
