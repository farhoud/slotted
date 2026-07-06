# Slotted

A room/resource booking system, built as a testbed for a spec-driven development workflow.

Slotted lets users book shared resources (conference rooms, equipment, etc.) for specific time slots, with conflict detection, cancellations, and (eventually) recurring bookings. The primary goal of this project is not the product itself, but validating whether a spec-first approach to development holds up in practice — from schema design through implementation to test coverage.

## Why this project

Booking systems look simple on the surface but hide a surprising number of edge cases:

- What exactly counts as a booking conflict (exact overlap vs. buffer time)?
- Is a booking stored in resource-local time or user-local time?
- What happens when a recurring booking is edited or canceled mid-series?
- Can a booking be canceled after it's already started?
- How do we prevent two people from double-booking the same slot at the same instant?

These are exactly the kinds of decisions a spec should resolve *before* code is written — which makes this a good project for stress-testing a spec-driven workflow.

## Tech Stack

**Frontend**
- [Next.js 15](https://nextjs.org/) (App Router) + React 19
- TypeScript
- Tailwind CSS + [shadcn/ui](https://ui.shadcn.com/)
- date-fns / Temporal (for date & timezone handling)

**Backend**
- Next.js Server Actions / API routes
- [Zod](https://zod.dev/) for schema validation (bridges spec → runtime → types)

**Database**
- PostgreSQL (via [Neon](https://neon.tech/) or [Supabase](https://supabase.com/))
- [Drizzle ORM](https://orm.drizzle.team/)

**Testing**
- [Vitest](https://vitest.dev/) for unit/integration tests
- [Playwright](https://playwright.dev/) for end-to-end tests

## Project Structure

```
/specs           → spec documents (source of truth for features & rules)
/app             → Next.js app router pages
/lib/schemas     → Zod schemas derived from specs
/lib/db          → Drizzle schema + queries
/lib/logic       → pure business logic (conflict detection, recurrence rules)
/tests           → Vitest + Playwright test suites
```

## Core Features (MVP scope)

- [ ] Create and manage bookable resources (e.g. "Conference Room A")
- [ ] Book a resource for a given time slot
- [ ] Reject conflicting bookings
- [ ] View a calendar of bookings per resource
- [ ] Cancel or edit an existing booking
- [ ] Recurring bookings (deliberately underspecified — used to test how the workflow handles ambiguity)

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the app.

## License

MIT