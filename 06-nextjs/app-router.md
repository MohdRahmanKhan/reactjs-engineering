
# Next.js App Router

## Overview

The App Router provides file-system-based routing,
nested layouts, Server Components and streaming
capabilities.

## Example Directory Structure

app/
    layout.tsx
    page.tsx
    loading.tsx
    error.tsx
    not-found.tsx
    dashboard/
        layout.tsx
        page.tsx
    products/
        page.tsx
        [id]/
            page.tsx
    api/
        health/
            route.ts

## Special Files

### page.tsx

Defines a publicly accessible route UI.

### layout.tsx

Defines shared UI across nested routes.

### loading.tsx

Provides loading UI using Suspense-based behavior.

### error.tsx

Defines an error boundary for an appropriate
route segment.

### not-found.tsx

Provides not-found UI.

### route.ts

Defines HTTP request handlers.

## Server Components

Components in the App Router are Server Components
by default unless a client boundary is introduced.

Suitable for:
- Server-side data access
- Rendering non-interactive content
- Reducing client JavaScript

## Client Components

The use client directive establishes a client
component boundary.

Suitable for:
- Event handlers
- Local state
- Effects
- Browser APIs

## Server Actions

Server Actions can support server-side mutations
and form workflows.

They must validate input and enforce authentication
and authorization independently.

## Caching and Revalidation

Caching strategies should consider:

- Data freshness requirements
- Request-specific data
- Cache invalidation
- Version-specific behavior
- Personalized content isolation

## Security Considerations

- Keep private credentials on the server.
- Validate every server-side mutation.
- Do not rely on hidden UI for authorization.
- Avoid exposing sensitive data through serialized props.

## Best Practices

- Keep client boundaries focused.
- Use nested layouts appropriately.
- Provide loading and error states.
- Avoid unnecessary client-side data fetching.
- Verify caching behavior against the installed version.

## References

- https://nextjs.org/docs/app

[Back to Handbook](../README.md)
