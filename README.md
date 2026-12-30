# CRM workspace
**05 / Full-stack engineering · business workflow prototype**

> A portfolio case study by Samuele Giovanni Lana. A CRM workspace concept exploring the relationship between lead discovery, record management, activity tracking and reporting.

`NEXT.JS`  ·  `REACT`  ·  `TYPESCRIPT`  ·  `SUPABASE`  ·  `TAILWIND CSS`

## 01 / Overview

A CRM is not simply a database with a user interface: it is a workspace for deciding what needs attention, finding context, and carrying a task forward. The experience was designed around that everyday loop rather than around a single dashboard.

The local prototype includes authentication and dashboard routes, lead discovery, records and detail views, activity, reporting, compliance-oriented views, and supporting API, migration and test files.

![Anonymized overview interface illustration](assets/overview-illustration.svg)

*Illustrative reconstruction, not an original screenshot. The layout, sample figures, names and report presentation are newly authored for this portfolio. No actual metrics, records or integrations are shown.*

## 02 / Review and follow-up

The lead workspace is a high-density interface where organisation matters as much as presentation. The implementation separates table and board components from record detail and contact-log components. That creates room for both quick scanning and focused review.

![Anonymized lead management illustration](assets/lead-review-illustration.svg)

*Illustrative reconstruction, not an original screenshot. The side-by-side arrangement, stages, filters, fictional records and sample timeline explain the workspace concept; they are not a claim that every shown control exists in the exact arrangement.*

## 03 / Product decisions

| Problem | Design response | Trade-off |
| --- | --- | --- |
| Operational information can become overwhelming. | Use a shared navigation shell and distinct task-oriented pages. | More views need consistent navigation and component behavior. |
| A record list and a stage-oriented workflow answer different questions. | Explore both table and board components for lead management. | Different representations must stay coherent when status changes. |
| Reviewing a lead is different from editing its details. | Provide a dedicated detail experience and contact-log component. | Detail context and record updates need predictable state handling. |
| Visually dense screens must remain legible. | Use semantic color tokens, neutral surfaces, subtle borders, consistent spacing and a restrained accent; the prototype includes light/dark theme tokens. | Visual restraint puts more responsibility on typography, grouping and status labels. |

The illustrations translate these priorities into a public, generic UI. They deliberately do not reproduce the original layout, brand, customer content or implementation.

## 04 / Information architecture

```mermaid
flowchart TD
    Workspace[Workspace shell] --> Overview[Dashboard]
    Workspace --> Discovery[Lead discovery]
    Workspace --> Records[Lead records]
    Workspace --> Activity[Events and activity]
    Workspace --> Reporting[Reports]
    Workspace --> Compliance[Compliance-oriented views]
    Records --> Table[Record table]
    Records --> Board[Stage board]
    Records --> Details[Record details]
    Details --> Log[Contact log]
```

This diagram summarizes the verified project structure without revealing private routes, payloads, implementation details or business rules.

## 05 / Engineering approach

```mermaid
flowchart LR
    A[Frontend components] --> B[Application routes and state]
    B --> C[API route modules]
    C --> D[Data and authentication layer]
    B --> E[Reporting and activity views]
    C -. Integration concept .-> F[External services]
```

| Layer | Technologies explored |
| --- | --- |
| Application | Next.js, React, TypeScript |
| Interface | Tailwind CSS, Radix UI, Framer Motion |
| State and data | TanStack Query, TanStack Table, Zustand |
| Input validation | Zod, React Hook Form |
| Persistence and authentication | Supabase client and SSR packages |
| Quality tooling | Vitest configuration and test files |

The source tree contains both application pages and reusable interface components. It includes a lead table, stage board, lead detail and contact-log elements, migration files and API modules. The technologies above were verified from dependencies and project structure, not inferred from the illustration.

## 06 / Prototype boundaries

This is a private-work prototype, not an open-source repository of the original CRM. The public material intentionally excludes original source code, actual customer and prospect information, proprietary workflows, database schema, endpoints, credentials and client-specific branding.

No production deployment, successful external integration, customer adoption, compliance certification, performance benchmark or business outcome is asserted. The images are public visual explanations using synthetic fixtures, not production screenshots or a live connected demo.

## Selected work

- [Photography portfolio](https://github.com/usersamuel123/photography-portfolio-case-study)
- [Real estate platform](https://github.com/usersamuel123/real-estate-platform-case-study)
- [Luxury property design](https://github.com/usersamuel123/luxury-property-design-case-study)
- [Salon appointment system](https://github.com/usersamuel123/salon-booking-case-study)
- [CRM workspace](https://github.com/usersamuel123/crm-workspace-case-study)

[View the complete selected-work portfolio →](https://github.com/usersamuel123/real-estate-platform-case-study/blob/main/PORTFOLIO.md)
