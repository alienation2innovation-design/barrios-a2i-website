# Barrios A2I Website

**A Next.js and TypeScript business website that presents AI automation services and hosts the public NEXUS assistant experience.**

[Open the live site](https://www.barriosa2i.com/) | [Browse application routes](app/) | [Review components](components/) | [Inspect tests](tests/)

## Why it matters

This repository shows the web application work around an AI assistant, not only a marketing page. It combines the public experience with authenticated routes, server-side integrations, structured email, billing and database boundaries that a production-oriented service needs.

The public code is useful as an integration case study: interface components, API routes, persistence, provider boundaries and operational configuration are visible together in one Next.js project.

## Architecture

```mermaid
flowchart LR
    Browser[Next.js interface] --> Routes[Application routes]
    Routes --> Nexus[NEXUS chat API]
    Routes --> Auth[Authentication boundary]
    Routes --> Billing[Stripe boundary]
    Routes --> Data[Prisma data layer]
    Routes --> Email[Email workflows]
    Nexus --> Guardrails[Conversation and request controls]
```

The application keeps external services behind server-side routes and library modules. Environment values are represented by placeholders in [`.env.example`](.env.example); live credentials are not stored in the repository.

## Key capabilities

- Responsive Next.js and React interface with reusable design components.
- Public NEXUS chat route with streaming-response handling and request controls.
- Authentication, profile and dashboard routes.
- Prisma-backed data access and server-side API modules.
- Stripe checkout and webhook integration boundaries.
- Structured email components and automated route/interface tests.

## Code map

| Area | Start here |
| --- | --- |
| Pages, layouts and API routes | [`app`](app/) |
| Reusable interface components | [`components`](components/) |
| Server-side integration modules | [`lib`](lib/) |
| Database schema | [`prisma`](prisma/) |
| Email templates | [`emails`](emails/) |
| Public assets | [`public`](public/) and [`assets`](assets/) |
| Automated checks | [`tests`](tests/) |

## Verify locally

Requirements: Node.js 24, npm and placeholder or development environment values appropriate to the route being exercised.

```powershell
npm ci --ignore-scripts
npx prisma generate
npx tsc --noEmit
node --test tests/brandIdentity.test.js tests/nexus-chat-route.test.mjs tests/nexus-sse-pump.test.mjs
```

The TypeScript check requires the generated Prisma client. The focused test command exercises brand-identity filtering and the NEXUS server route without starting the website. Browser-facing homepage tests require a local server, and a complete production build evaluates environment-dependent routes, so both should be run only with a reviewed local configuration. No deployment is required to inspect the code or run the bounded checks above.

## Status and limits

This is the public source for an actively used website, but source visibility is not a claim that every route or integration is enabled in production. Authentication, billing, database, email and provider behavior depend on external accounts and environment configuration that are intentionally excluded.

The `portfolio` branch is the employer-facing source view. The production branch remains separate so presentation improvements do not alter the deployed website. Historical design artifacts and local assistant instructions are excluded from this curated branch when they are not required to understand or build the application.

## Ownership and terms

Gary J. Barrios directs the product, automation and website implementation using AI-assisted engineering tools. Third-party frameworks, services and packages retain their own licenses.

[GitHub profile](https://github.com/alienation2innovation-design) | [LinkedIn](https://www.linkedin.com/in/gary-barrios-ai-automation/) | [Live site](https://www.barriosa2i.com/)
