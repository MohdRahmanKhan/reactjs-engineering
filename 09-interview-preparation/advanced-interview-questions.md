
# Advanced React.js Interview Questions

## 1. What is React Fiber?

Fiber is React's internal reconciliation architecture.
It represents rendering work in units and supports
scheduling, prioritization and interruptible rendering.

## 2. What is reconciliation?

Reconciliation determines how the previous rendered
structure should change to match the next UI description.

## 3. What causes a React component to re-render?

State updates, parent renders, context changes and
external store subscription updates can cause rendering.

## 4. Does React.memo prevent every re-render?

No. It can skip renders when props remain unchanged,
but state and context updates can still trigger rendering.

## 5. What is the difference between useMemo and useCallback?

useMemo caches a calculated value.
useCallback caches a function reference.

Both are performance optimization tools.

## 6. What is a stale closure?

A closure captures values from the render in which
it was created.

A stale closure occurs when later execution uses
captured values that are no longer appropriate.

Correct dependencies and functional state updates
can address common cases.

## 7. Why should state be immutable?

Immutable updates help React and state management
libraries identify changes through reference comparisons.

They also improve predictability and debugging.

## 8. What is automatic batching?

React can group multiple state updates into a
single rendering operation.

Modern React roots support batching across many
asynchronous update sources.

## 9. What is the difference between useEffect and useLayoutEffect?

useEffect synchronizes with external systems after
a commit.

useLayoutEffect runs before browser repaint and is
useful for synchronous layout measurements.

## 10. How would you optimize a slow React application?

Measure performance using profiling tools.

Identify expensive renders, unnecessary state updates,
large lists, network delays and bundle size issues.

Apply targeted improvements and measure again.

## 11. Context API vs Redux Toolkit?

Context distributes shared values through a tree.

Redux Toolkit provides centralized state management,
explicit updates, middleware and development tooling.

## 12. What is prop drilling?

Passing props through intermediate components that
do not directly need the values.

Composition or context can reduce unnecessary drilling.

## 13. What are error boundaries?

Components that isolate certain rendering errors
and display fallback UI.

They do not automatically catch all asynchronous
or event-handler errors.

## 14. What is hydration?

Hydration attaches React behavior to server-generated
HTML in the browser.

Initial server and client output should match.

## 15. What is Suspense?

Suspense coordinates fallback UI while compatible
child components or resources are not ready.

## 16. What is concurrent rendering?

A rendering model that allows React to prepare
and prioritize UI updates, potentially interrupting
or discarding rendering work.

## 17. What is the difference between CSR and SSR?

CSR performs relevant rendering work in the browser.

SSR generates HTML on the server for a request.

## 18. What are React Server Components?

Components that execute on the server and can
access server-side resources without sending their
component implementation to the browser.

## 19. How do you prevent unnecessary API requests?

Use caching, request deduplication, appropriate
dependencies, cancellation and suitable debounce behavior.

## 20. How do you handle race conditions in search?

Cancel obsolete requests or track request identity
so that outdated responses cannot overwrite newer results.

## 21. How do you design scalable React applications?

Use feature-based organization, clear module
boundaries, suitable state management, reusable
components and automated testing.

## 22. How do you secure protected routes?

Use client-side checks for navigation experience
and enforce authentication and authorization on
the backend.

## 23. How do you handle large lists?

Use server-side pagination, virtualization,
incremental loading and stable keys.

## 24. What is optimistic UI?

Updating the visible interface before the server
confirms a mutation.

The application must reconcile the result and
recover appropriately when the operation fails.

## 25. How do you test a React application?

Combine focused unit and component tests,
integration tests and end-to-end tests based on risk.

[Back to Handbook](../README.md)
