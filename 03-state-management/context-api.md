
# React Context API

## Overview

Context allows components to access shared values
without manually passing props through every
intermediate component.

## Core APIs

- createContext
- Context Provider
- useContext

## Common Use Cases

- Theme configuration
- Language and localization
- Authentication information
- Application configuration
- Shared feature settings

## Context and Re-rendering

When a provider value changes, React updates
components that consume that context.

React.memo does not prevent a component from receiving
an updated context value.

## Performance Strategies

- Split unrelated contexts.
- Avoid unnecessary provider value changes.
- Separate frequently changing and stable values.
- Keep providers close to the components that need them.
- Memoize provider values when beneficial.

## Context vs Redux

Context is primarily a mechanism for passing shared
values through a component tree.

Redux provides a centralized state management model
with explicit updates, middleware, selectors and
development tooling.

## When to Use Context

- Shared configuration
- Relatively stable application values
- Limited cross-component state
- Feature-specific providers

## When to Consider Redux

- Complex shared state
- Frequent coordinated updates
- Large application workflows
- Advanced debugging requirements
- Centralized state transitions

## Best Practices

Do not place every application state value inside
one global context.

Select the simplest state management approach that
satisfies the application requirements.

## References

- https://react.dev/learn/passing-data-deeply-with-context
- https://react.dev/reference/react/useContext

[Back to Handbook](../README.md)
