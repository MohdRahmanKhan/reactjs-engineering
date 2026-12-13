
# Advanced React Hooks

## useMemo

Caches the result of a calculation between renders
when its dependencies remain unchanged.

Use cases:
- Expensive calculations
- Large data transformations
- Derived collections
- Stable values for memoized children

Memoization is a performance optimization, not a
requirement for application correctness.

## useCallback

Caches a function reference between renders.

Useful when:
- Passing callbacks to memoized child components.
- Maintaining stable dependencies where appropriate.

It does not prevent the parent component from rendering.

## useLayoutEffect

Synchronizes layout-related logic before browser repaint.

Use cases:
- Measuring element dimensions
- Positioning overlays
- Preventing visible layout flicker

Prefer useEffect when synchronous layout work is unnecessary.

## useImperativeHandle

Customizes the imperative handle exposed through a ref.

Typical use cases:
- Focus management
- Scroll controls
- Limited imperative component APIs

Prefer declarative props for normal component communication.

## useTransition

Marks state updates as non-urgent.

Useful for expensive UI transitions where urgent user
interactions should remain responsive.

It should not be used to directly control text input values.

## useDeferredValue

Allows a non-urgent part of the UI to render using
a deferred version of a value.

Useful for expensive search results and large lists.

It is not equivalent to debouncing network requests.

## useId

Generates identifiers suitable for accessibility
relationships such as labels and form controls.

Do not use useId to generate list keys.

## useSyncExternalStore

Subscribes React components to external stores while
supporting consistent snapshots.

## Engineering Considerations

- Measure performance before adding memoization.
- Keep dependency arrays accurate.
- Avoid premature optimization.
- Select hooks based on the actual problem.

## References

- https://react.dev/reference/react/hooks

[Back to Handbook](../README.md)
