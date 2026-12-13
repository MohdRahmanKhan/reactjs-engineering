
# Lazy Loading and Code Splitting

## Overview

Code splitting divides application JavaScript into
smaller bundles that can be loaded when required.

Lazy loading delays loading a resource until it
is needed.

## Benefits

- Smaller initial JavaScript bundles
- Reduced initial parsing and execution
- Improved initial loading experience
- Better resource utilization

## React.lazy

React.lazy enables loading a component through
a dynamic import.

It is commonly used with Suspense.

## Suspense

Suspense displays fallback content while supported
children are waiting for required resources.

It supports lazy-loaded components and compatible
Suspense-enabled data sources.

Ordinary data fetching inside useEffect does not
automatically activate Suspense.

## Route-Based Code Splitting

Load JavaScript associated with a route when
the user navigates to that route.

Suitable for:
- Dashboards
- Admin panels
- Settings pages
- Reporting modules

## Component-Based Code Splitting

Load expensive or infrequently used components
only when required.

Examples:
- Rich text editors
- Charts
- Advanced filters
- Large dialogs

## Error Handling

Dynamic imports can fail because of network errors
or outdated deployment assets.

Use appropriate error boundaries and recovery behavior.

## Trade-offs

Excessive code splitting can introduce:

- Additional network requests
- Loading waterfalls
- Visible loading states
- Increased implementation complexity

## Best Practices

- Split at meaningful feature boundaries.
- Provide accessible loading states.
- Avoid unnecessary small chunks.
- Prefetch likely navigation targets when appropriate.
- Analyze bundle size and runtime performance.

## References

- https://react.dev/reference/react/lazy
- https://react.dev/reference/react/Suspense

[Back to Handbook](../README.md)
