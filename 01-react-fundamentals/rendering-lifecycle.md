
# React Rendering Lifecycle

## Overview

React updates the user interface through rendering
and committing changes.

## Rendering Flow

1. Initial render or state update
2. Update scheduling
3. Component execution
4. Reconciliation
5. Commit phase
6. Effect execution

## Initial Rendering

React calls components to determine the initial UI
and commits the required changes.

## Re-rendering

A component may render again when:

- Its state changes.
- Its parent renders.
- A consumed context value changes.
- A subscribed external store changes.

Memoization may allow React to skip some rendering work.

## Commit Phase

During the commit phase, React applies changes to the
DOM or another host environment and updates refs.

## useEffect

useEffect synchronizes a component with external systems.

Common examples:
- Network synchronization
- Event listeners
- Subscriptions
- Timers

Effects run after a commit. Their exact timing relative
to browser painting can depend on the update.

## useLayoutEffect

useLayoutEffect runs after DOM mutations and before
the browser repaints.

It is useful for layout measurements but can block painting.

## Effect Cleanup

Cleanup is important when removing listeners, clearing
timers, disconnecting subscriptions or cancelling requests.

Cleanup runs before the effect is set up again with changed
dependencies and when the component is removed.

## Strict Mode

Strict Mode enables additional development-only checks.

It may perform extra renders and effect setup/cleanup
cycles to identify unsafe side effects.

## Best Practices

- Avoid side effects during rendering.
- Use event handlers for user-triggered actions.
- Derive values directly during rendering when possible.
- Keep effect dependencies accurate.
- Clean up external subscriptions.

## References

- https://react.dev/learn/render-and-commit
- https://react.dev/reference/react/StrictMode

[Back to Handbook](../README.md)
