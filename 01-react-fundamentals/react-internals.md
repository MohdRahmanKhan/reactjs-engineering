
# React Internals

## Overview

React is a declarative, component-based JavaScript library
for building user interfaces.

Instead of manually updating the DOM, developers describe
the desired UI based on application state. React determines
how to update the rendered output.

## Core Concepts

### Declarative Programming

Developers describe what the UI should look like for a
given state rather than specifying every DOM operation.

Benefits:
- Predictable UI behavior
- Improved maintainability
- Reduced manual DOM manipulation

### Component-Based Architecture

Applications are divided into reusable, independent components.

Components receive inputs through props and can manage
their own state.

### React Elements

React elements are immutable descriptions of the UI.
They describe what React should render.

### React Fiber

Fiber is React's internal reconciliation architecture.

A Fiber represents a unit of work and contains information
about a component, its state, relationships and pending updates.

Fiber enables:
- Prioritized updates
- Interruptible rendering for concurrent work
- Scheduling
- Incremental processing of rendering work

### React Rendering Phases

1. Trigger: An initial render or update is scheduled.
2. Render: React calculates the next UI representation.
3. Commit: React applies the required host environment changes.

The render phase must remain pure because React may restart
or discard rendering work.

## Concurrent Rendering

Concurrent rendering allows React to prepare UI updates
without necessarily blocking urgent interactions.

It does not mean JavaScript executes React components
on multiple threads.

Transitions can mark non-urgent updates so that urgent
updates remain responsive.

## Engineering Best Practices

- Keep rendering logic pure.
- Avoid mutating props and state.
- Use stable keys for list elements.
- Avoid unnecessary effects.
- Keep component responsibilities focused.

## References

- https://react.dev/learn
- https://react.dev/learn/render-and-commit

[Back to Handbook](../README.md)
