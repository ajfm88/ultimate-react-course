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

## The Profiler Developer Tool

The other half of the **React DevTools** (besides **Components**). Demo uses the **Atomic Blog** project.

- 👉 **Profiler** analyzes **renders and re-renders**: **which** components rendered, **why**, and **how long** each render took
- **Setup:** ⚙️ Settings → **Profiler** tab → enable **"Record why each component rendered while profiling"**
  - Shows one of the **3 re-render reasons** (state, context, parent)
  - ☝️ Resets on page reload, so re-enable it after reloading
- **Usage:** click **record** ⏺ → update some state in the app → **stop** recording

### Reading the results

- **Flamegraph:** another view of the **component tree**
  - **Gray** = **did not render** in that commit
  - **Colored** = rendered; **the more yellow, the longer** it took
- **Ranked:** components **sorted by render time**
- **Commits** (bars at the top): **each one is one re-render**
- Selecting a component shows **why it rendered**, e.g. *"Hook 2 changed"* (the 2nd hook in that component, here the `useState` for the search query) or *"Context changed"*

### Experiments in Atomic Blog

| Action | What re-rendered | Why |
|---|---|---|
| Typing in the **search** field (state in `PostProvider`) | `PostProvider` + **context consumers** (`Header`, `Results`, `FormAddPost`, `List`, …). `App`, `Main`, `Posts` stay **gray** | Hook changed in the provider → **context changed** for consumers. `Main` and `Posts` don't consume the context |
| **Fake dark mode** button (state in `App`) | **Every component** | Hook 1 changed in `App` → **parent re-rendered**, so the whole tree re-renders (consumers report "context changed"; explained later) |
| Typing in the **add-post form** | Only `FormAddPost` | **Local state**, and the component has **no children** |
| **Adding a post** | Context consumers; `Footer`, `Main` don't re-render | Context value changed |

> 👉 When the **top component** of the tree re-renders, **all its child components re-render** too.
