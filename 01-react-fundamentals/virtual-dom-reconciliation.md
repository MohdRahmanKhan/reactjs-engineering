
# Virtual DOM and Reconciliation

## Virtual DOM

The Virtual DOM is a conceptual representation of the UI
maintained in memory.

React uses element descriptions and its internal Fiber tree
to determine how the rendered interface should change.

## Reconciliation

Reconciliation is the process of comparing the previous
rendered structure with the next desired structure.

React determines which components and host elements can
be preserved, updated or replaced.

## Reconciliation Rules

### Different Element Types

When an element changes to a different type, React generally
replaces the corresponding subtree.

### Same Element Types

React can preserve the existing element or component
and update its properties.

### Keys

Keys help React identify sibling elements across renders.

Good keys:
- Stable database identifiers
- Unique resource identifiers

Avoid:
- Random values generated during rendering
- Array indexes when items can be reordered or removed

## State Preservation

React associates component state with its position,
component type and key in the rendered tree.

Changing a component's key can intentionally reset its state.

## Rendering vs DOM Updates

A component rendering does not necessarily mean that
the browser DOM will be modified.

React calculates the next output and commits only
the required host changes.

## Performance Considerations

The Virtual DOM does not guarantee that every React
application is faster than direct DOM manipulation.

Performance depends on component structure, rendering cost,
state updates and the amount of work performed.

## Common Interview Questions

1. What is reconciliation?
2. Why are stable keys important?
3. What happens when a component key changes?
4. Does every re-render update the DOM?
5. How does React preserve component state?

## References

- https://react.dev/learn/rendering-lists
- https://react.dev/learn/preserving-and-resetting-state

[Back to Handbook](../README.md)
