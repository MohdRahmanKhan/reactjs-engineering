
# Custom Hooks

## Overview

Custom hooks encapsulate reusable stateful logic.

Their names conventionally begin with use.

Custom hooks share logic, not automatically the same
state instance between different components.

## Common Custom Hook Designs

### useDebounce

Purpose:
Delay updating a derived value until input activity
has paused for a specified duration.

Applications:
- Search input
- Filtering
- Delayed validation

Considerations:
- Timer cleanup
- Dependency changes
- Request cancellation

### useFetch

Purpose:
Encapsulate basic asynchronous data-fetching behavior.

Responsibilities:
- Loading state
- Error state
- Response handling
- Request cancellation
- Stale response protection

For complex server-state management, consider a
dedicated query library instead.

### useLocalStorage

Purpose:
Synchronize suitable non-sensitive values with
browser local storage.

Considerations:
- JSON serialization
- Invalid stored data
- Storage availability
- Server-side rendering compatibility

### usePagination

Purpose:
Manage pagination parameters and navigation.

Responsibilities:
- Current page
- Page size
- Total records
- Boundary validation

### useMediaQuery

Purpose:
Subscribe to browser media-query changes.

Considerations:
- Listener cleanup
- Server rendering
- Initial snapshot consistency

## Design Principles

- Follow the single responsibility principle.
- Expose a clear and minimal interface.
- Keep side effects isolated.
- Handle errors and cleanup.
- Avoid unnecessary abstractions.
- Test observable behavior.

## References

- https://react.dev/learn/reusing-logic-with-custom-hooks

[Back to Handbook](../README.md)
