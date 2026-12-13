
# State Management Strategies

## Overview

Different categories of state require different
management approaches.

## State Categories

| State Type | Recommended Approach |
|---|---|
| Local UI State | useState |
| Complex Local State | useReducer |
| Shared Configuration | Context API |
| Complex Global State | Redux Toolkit |
| Server State | RTK Query or TanStack Query |
| Navigation State | Router |
| Form State | React Hook Form or local state |
| Derived State | Calculate during rendering |

## Local State

Keep state close to the components that own it.

Examples:
- Modal visibility
- Input values
- Selected tab
- Dropdown visibility

## Global Client State

Use global state for information shared across
multiple independent application features.

Examples:
- Application preferences
- Shared client workflows
- Cross-feature selections

## Server State

Server state is remote data that may become stale
or change outside the client application.

Important requirements:
- Caching
- Refetching
- Request deduplication
- Loading and error handling
- Mutation and cache invalidation

## URL State

Store suitable navigation-related information in
the URL.

Examples:
- Search query
- Filters
- Pagination
- Sorting

Benefits:
- Shareable URLs
- Browser navigation support
- Restorable application views

## Derived State

Avoid storing information that can be calculated
from existing state.

Duplicated state can become inconsistent.

## Decision Strategy

1. Identify the state owner.
2. Determine how many components require it.
3. Identify whether it is client or server state.
4. Evaluate update frequency.
5. Select the simplest suitable solution.

[Back to Handbook](../README.md)
