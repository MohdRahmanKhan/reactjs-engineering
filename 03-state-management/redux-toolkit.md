
# Redux Toolkit

## Overview

Redux Toolkit is the recommended approach for writing
Redux application logic.

It simplifies store configuration, reducer development,
immutable updates and asynchronous workflows.

## Core Concepts

### Store

The store contains the Redux application state.

### Action

An action describes an event that occurred.

### Reducer

A reducer calculates the next state from the previous
state and an action.

Reducers should not perform external side effects.

### Dispatch

Dispatch sends an action to the store.

### Selector

A selector reads or derives information from state.

## Redux Toolkit APIs

### configureStore

Configures the store, reducers, default middleware
and development tooling.

### createSlice

Combines slice state, reducer logic and generated
action creators.

Redux Toolkit uses Immer to support immutable updates
through draft mutation syntax.

### createAsyncThunk

Manages asynchronous operations through lifecycle actions:

- Pending
- Fulfilled
- Rejected

### createSelector

Creates memoized selectors for derived state.

### RTK Query

Provides server-state management capabilities including:

- Data fetching
- Request deduplication
- Caching
- Cache invalidation
- Mutation handling
- Refetching

## Redux Data Flow

User Interaction
    -> Dispatch Action
    -> Reducer
    -> Updated Store
    -> Selector
    -> Component Update

## Best Practices

- Organize state by feature.
- Keep state serializable.
- Avoid unnecessary duplicated state.
- Use normalized structures for complex collections.
- Keep transient UI state local where appropriate.
- Prefer RTK Query for suitable server-state workflows.

## References

- https://redux-toolkit.js.org/
- https://redux.js.org/style-guide/

[Back to Handbook](../README.md)
