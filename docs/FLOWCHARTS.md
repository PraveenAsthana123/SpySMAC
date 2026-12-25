# Flowcharts

> Derived from the page and route structure. Shows what exists, not how well it works.

## 1. Navigation flow (areas and page counts)

```mermaid
flowchart TD
  Start([Visitor opens app]) --> Home[Home page]
```

## 2. Request processing flow

```mermaid
flowchart LR
  B[Browser] --> P[Next.js page]
  P --> R[API route]
  R --> L[Business logic]
  L --> S[JSON response]
  S --> B
```

Routes using a database: 0 of 0; with an auth signal: 0; calling Ollama: 0.

## 3. Build and release flow

```mermaid
flowchart LR
  C[Clone] --> I[npm ci]
  I --> B[npm run build]
  B --> T{Tests}
  T --> R[Release]
```

Last audit result: NOT RUN (no package.json). Test stage: NO TESTS FOUND.
