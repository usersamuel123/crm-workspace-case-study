# LevarisUp CRM — original frontend portfolio

**[Open the original frontend preview ↗](https://usersamuel123.github.io/crm-workspace-case-study/)**
**05 / Full-stack engineering · private business workflow project**

> Portfolio case study by Samuele Giovanni Lana. The public preview is compiled from the original project's React/TypeScript interface components, Tailwind styles, navigation and visual system, with a new isolated local data adapter. It is not a redesigned mockup.

`NEXT.JS`  ·  `REACT`  ·  `TYPESCRIPT`  ·  `TAILWIND CSS`  ·  `RADIX UI`

## Public frontend

The public site uses the original layout, typography, UI components and Italian interface copy for the Dashboard, Lead workspace, lead-detail page and dialogs, Events calendar, Reports, and Blacklist. The production-style static bundle contains only the reviewed frontend and its frontend dependencies. All record names, events, contact histories, pipeline values and statuses are fictional examples.

| Explore | Preview capability |
| --- | --- |
| Dashboard | Metric cards, pipeline distribution, today's events and recent leads, derived from local sample fixtures |
| Lead records | Search, category/city/status filters, original table and Kanban layouts, drag-and-drop status changes and local edit/create dialog |
| Record detail | Original record layout, tabs, pipeline context, contact-log and restriction controls using local state |
| Events | Original calendar navigation, events and local event editing/completion |
| Report | Original reporting layout and calculations from fictional records |
| Blacklist | Original management layout with locally simulated restriction actions |
| Lead Finder / Compliance | Navigation retained, private integrations and internal monitoring disabled explicitly |

Authentication, real data acquisition, live API calls, real contact channels, backend/database access and internal compliance monitoring are not part of this public version. Contact links are disabled, and data changes reset when the page reloads. No real submission is performed.

## Design rationale

A CRM is not simply a database with a user interface: it is a workspace for deciding what needs attention, finding context, and carrying a task forward. The experience was designed around that everyday loop rather than around a single dashboard.

The original frontend employs a persistent navigation shell, semantic color tokens, neutral surfaces, subtle borders, consistent spacing, light/dark theme tokens and status-specific visual indicators. A lead list and stage-oriented workflow answer different questions, so a table and board are provided rather than forcing one representation to serve every task.

The dedicated record detail and contact-log components support focused review. Calendar and reporting use a distinct page hierarchy for time-based tasks and operational insights. This division makes it easier to preserve predictable state handling within each activity.

## Information architecture

```mermaid
flowchart TD
    Workspace[Workspace shell] --> Overview[Dashboard]
    Workspace --> Records[Lead records]
    Workspace --> Activity[Events and activity]
    Workspace --> Reporting[Reports]
    Workspace --> Restriction[Blacklist]
    Workspace -. Private integration omitted .-> Discovery[Lead Finder]
    Workspace -. Private monitoring omitted .-> Compliance[Compliance]
    Records --> Table[Record table]
    Records --> Board[Stage board]
    Records --> Details[Record details]
    Details --> Log[Contact log]
```

## Engineering and privacy

The private application was built around Next.js, React, TypeScript, Tailwind CSS, Radix UI, TanStack Query and Table, Zod, React Hook Form, and Supabase client/SSR packages. Its backend, original database types, API routes, migration files, server middleware, authentication, and environment configuration are withheld.

For the public version, only the approved interface and public visual elements were retained. Server and API-dependent logic was removed and replaced with an in-memory sample-data provider. Navigation is local; a static-site-compatible production build uses relative asset URLs, no source maps and no backend endpoints. A Content Security Policy prohibits outbound connections and real form submissions. The production build and DOM navigation across the main views were checked; the public bundle is not a connected deployment of the original application.

No original customer or prospect information, proprietary data model, credentials, private business integration or measurable actual business result is published. There are no claims of production security guarantees, compliance certification, performance benchmarks, customer adoption or commercial conversion in the sample preview.

## Selected work

- [Photography portfolio](https://github.com/usersamuel123/photography-portfolio-case-study)
- [Real estate platform](https://github.com/usersamuel123/real-estate-platform-case-study)
- [Luxury property design](https://github.com/usersamuel123/luxury-property-design-case-study)
- [Salon appointment system](https://github.com/usersamuel123/salon-booking-case-study)
- [CRM workspace](https://github.com/usersamuel123/crm-workspace-case-study)

[View the complete selected-work portfolio →](https://github.com/usersamuel123/real-estate-platform-case-study/blob/main/PORTFOLIO.md)
