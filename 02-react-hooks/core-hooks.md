
# Core React Hooks

## Overview

Hooks allow function components to use React state,
effects, context and other React capabilities.

## useState

Manages local component state.

Important concepts:
- State behaves like a snapshot for each render.
- State updates schedule another render.
- React may batch multiple state updates.
- Functional updates are useful when the next state
  depends on the previous state.
- Objects and arrays should be updated immutably.

## useEffect

Synchronizes components with external systems.

Dependency behavior:
- No dependency array: runs after every committed render.
- Empty dependency array: setup on mount, cleanup on
  unmount, with additional development checks possible.
- Dependency array: re-synchronizes when dependencies change.

Common mistakes:
- Missing dependencies
- Infinite update loops
- Missing cleanup
- Using effects for derived state
- Stale closures

## useRef

Stores a mutable value across renders without scheduling
a render when the value changes.

Use cases:
- DOM element references
- Timer identifiers
- External instance references
- Values not required for rendering

## useContext

Reads and subscribes to a context value.

Useful for:
- Theme
- Locale
- Authentication context
- Shared application configuration

Consumers can re-render when the context value changes.

## useReducer

Manages state transitions using a reducer function.

Suitable for:
- Complex forms
- Related state transitions
- Multi-step workflows
- State machines with explicit actions

## Rules of Hooks

- Call ordinary hooks at the top level.
- Do not call ordinary hooks conditionally or in loops.
- Call hooks from React components or custom hooks.
- Follow the React Hooks linting rules.

React's special use API has different conditional-call rules.

## References

- https://react.dev/reference/react/hooks

[Back to Handbook](../README.md)
