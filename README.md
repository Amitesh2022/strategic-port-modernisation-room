# Strategic Port Modernisation Room

## One-sentence benefit

Helps European ports coordinate security, electrification, digital infrastructure, and investment programmes.

## Live demo

[Watch the product demo](docs/demo.webm)

## Screenshots

![Strategic Port Modernisation Room](docs/screenshot.png)

## Main features

- See port programmes in one shared view.
- Search by programme, owner, or status.
- Add a modernisation programme.
- Assign priority and responsibility.
- Follow work from draft to approval.
- Track service health and urgent blockers.

## Technology used

- Angular and TypeScript for the browser application.
- Spring Boot and Java for the service.
- Automated component and Java tests.

## Installation instructions

```bash
npm ci
npm start
cd backend
mvn spring-boot:run
```

## Commercial licensing/contact

For commercial use or a tailored version, contact [Amitesh2022](https://github.com/Amitesh2022).

## Business problem and users

Ports must improve capacity, security, clean energy, digital operations, and workforce skills at the same time. Port authorities, terminal operators, security teams, investors, and public agencies use this room.

## Key workflows

Review modernisation programmes, find urgent blockers, add a programme, assign an owner, and follow it until approval.

## Angular highlights

Angular provides structured pages, fast shared updates, reliable service calls, reusable sections, server rendering, and clear loading and error states. Automated checks confirm the main screen and service connection.

## Java backend highlights

The Java service lists, searches, creates, and updates real port programmes. It checks requests, returns clear errors, provides a health check, and includes Java tests.

## Architecture and state flow

The browser calls the Java service. The service checks and stores each programme, then returns the saved result so the screen updates.

## Accessibility and responsive behaviour

Controls have clear labels, visible focus, readable status words, keyboard support, and layouts that adapt to phones, tablets, and desktops.

## Verification commands

```bash
npm test -- --watch=false
npm run build
npm audit --audit-level=high --omit=dev
cd backend && mvn test package
```

## Structure

- `src` contains the Angular application and tests.
- `backend` contains the Java service and tests.
- `docs` contains the screenshot and demo.

## Tradeoffs

Information is stored in memory for easy setup. A production service would add secure access, maps, budgets, permits, and audit history.

## Roadmap

Add shore-power projects, port-security assessments, cargo-flow data, worker-skills plans, funding milestones, and resilience exercises.
