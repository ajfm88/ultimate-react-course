# Performance Optimization & Advanced useEffect

## Performance Optimization and Wasted Renders

### Performance optimization tools

| 1️⃣ Prevent wasted renders                        | 2️⃣ Improve app speed / responsiveness | 3️⃣ Reduce bundle size                   |
| ------------------------------------------------ | ------------------------------------- | --------------------------------------- |
| `memo`                                           | `useMemo`                             | Using **fewer 3rd-party packages**      |
| `useMemo`                                        | `useCallback`                         | **Code splitting** and **lazy loading** |
| `useCallback`                                    | `useTransition`                       |                                         |
| Passing elements as `children` or a regular prop |                                       |                                         |

- `memo` **memoizes components**; `useMemo` / `useCallback` memoize **objects and functions**
- 👉 **No need to use them all the time**: the goal is to have them in the toolbox and learn **when** each one is needed

> 👋 This list of tools and techniques is, by no means, exhaustive. You're already doing many optimizations by following the best practices shown so far (e.g. **not defining components inside other components**).

### When does a component instance re-render?

👉 A component instance **only** gets re-rendered in **3 situations**:

1. 🧠 **State changes**
2. 🌐 **Context changes** (a context the component is subscribed to)
3. 👨‍👩‍👧 **Parent re-renders** (all child components re-render too)

- 🚨 **Changing props does NOT re-render a component.** It only _looks_ that way: props change **because the parent re-rendered**, and the child re-renders **anyway** when its parent does

> 👋 **Remember:** a render does **not** mean the **DOM actually gets updated**. It just means the component function gets called (new virtual DOM, diffing, reconciliation). But this can be an **expensive operation**.

### Wasted renders

- 👉 **Wasted render:** a render that **didn't produce any change in the DOM**. All the calculations were done for nothing
- **Usually no problem, as React is very fast!**
- 👉 **Only a problem** when they happen **too frequently** or when the **component is very slow** → the app feels **laggy and unresponsive** (e.g. UI not updating fast enough after a user action)
