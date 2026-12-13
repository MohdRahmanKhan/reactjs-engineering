
# React Rendering Optimization

## Overview

React performance optimization should begin with
measurement rather than assumptions.

## Common Performance Problems

- Expensive component rendering
- Excessive global state updates
- Large unvirtualized lists
- Unstable object and function references
- Unnecessary effects
- Expensive data transformations
- Blocking JavaScript execution

## React.memo

Allows React to skip some component renders when
props remain unchanged.

By default, props are compared using Object.is.

It does not block updates caused by the component's
own state or consumed context.

## useMemo

Caches expensive calculation results.

## useCallback

Caches function references when stable references
provide a measurable benefit.

## State Colocation

Move state closer to the components that need it.

This can reduce the scope of unnecessary rendering.

## List Virtualization

Render only the visible portion of a large list
instead of mounting every item.

Common libraries:
- react-window
- TanStack Virtual

## Debouncing and Throttling

Debouncing delays execution until activity pauses.

Throttling limits execution frequency over time.

Useful for search, scroll and resize-related workflows.

## React Compiler

When enabled in a compatible project, React Compiler
can automatically optimize some component rendering
and value memoization.

Manual memoization decisions should consider the
project's compiler configuration.

## Performance Measurement

Tools:
- React DevTools Profiler
- Browser Performance panel
- Lighthouse
- Network panel

## Optimization Workflow

1. Identify slow user interactions.
2. Record performance measurements.
3. Locate expensive rendering or network operations.
4. Apply targeted improvements.
5. Measure again.
6. Document the results.

## Web Performance Metrics

- LCP: Largest Contentful Paint
- INP: Interaction to Next Paint
- CLS: Cumulative Layout Shift

## References

- https://react.dev/reference/react/memo
- https://react.dev/reference/react/Profiler
- https://web.dev/vitals/

[Back to Handbook](../README.md)
