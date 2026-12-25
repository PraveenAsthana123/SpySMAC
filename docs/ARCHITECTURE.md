# Architecture

> Derived from the code (routes, dependencies, migrations). Not reviewed by the owner. ATAM, ADRs and sequence diagrams for behaviour are NOT DOCUMENTED here unless listed in the README.

## 1. Context (C4 level 1)

```mermaid
flowchart LR
  U[User / staff] --> P[SpySMAC web app]
```

## 2. Containers (C4 level 2)

```mermaid
flowchart TB
  subgraph App[Next.js app]
    UI[Pages: none]
    API[API routes: 0]
    UI --> API
  end
```

## 3. Components found

- Pages: 0; API routes: 0
- Migrations: none
- Dependencies: 

## 4. Data flow

No API routes found.

## 5. Decisions and risks

- ADRs / ATAM: NOT DOCUMENTED
- Runtime verification of this document: NOT RUN
