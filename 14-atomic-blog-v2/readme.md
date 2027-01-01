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

## A Surprising Optimization Trick With `children`

👉 Pass a slow component **as `children` (or any other prop)** so it **doesn't re-render** when the component receiving it updates its state. Not used all the time, but it shows how React works internally.

### The problem

`SlowComponent` renders a **100,000-item list** (lower the `length` if it's too slow). It sits inside a counter that updates state:

```jsx
export default function Test() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <h1>Slow counter?!?</h1>
      <button onClick={() => setCount((c) => c + 1)}>Increase: {count}</button>
      <SlowComponent />
    </div>
  );
}
```

- Every click updates `count` → `Test` re-renders → **`SlowComponent` re-renders too**, even though it **doesn't use the state**
- Result: ~half a second of lag per click

### The fix: pass it in as `children`

```jsx
function Counter({ children }) {
  const [count, setCount] = useState(0);
  return (
    <div>
      <h1>Slow counter?!?</h1>
      <button onClick={() => setCount((c) => c + 1)}>Increase: {count}</button>

      {children}
    </div>
  );
}

export default function Test() {
  return (
    <div>
      <h1>Slow counter?!?</h1>
      <Counter>
        <SlowComponent />
      </Counter>
    </div>
  );
}
```

- Same UI and same component tree, but clicks are now **instant**. The Profiler shows `Counter` rendered and **`SlowComponent` did not**

### Why it works

- `<SlowComponent />` is **created before `Counter` re-renders**, then passed in as a prop
- So it **can't have been affected** by `Counter`'s state change: it already exists
- 👉 React **bails out of re-rendering** it, since nothing inside it could have changed
- Works the same with **any prop**, not just `children` (e.g. `<Counter show={<SlowComponent />} />`)

### The same thing happens with context providers

- Typing in the search updates state in **`PostProvider`**, a regular component, so all its children *should* re-render
- But the Profiler shows that components like **`Main` and `Posts` don't**: everything inside the provider was **passed in as `children`**, so it was created before `PostProvider` re-rendered
- Only **context consumers** re-render, and the reason they show is **"context changed"**, not "parent re-rendered"

> 👉 If a slow component sits inside one that updates state it doesn't need, refactor so it's **passed in as a prop/children**.

## Understanding `memo`

### What is memoization?

- 👉 **Memoization:** optimization technique that executes a **pure function once** and saves the result in memory (a **cache**). If we try to execute the function again with the **same arguments as before**, the previously saved result is returned, **without executing the function again**
  - Makes sense: in a pure function, same inputs → same output
  - **New inputs** → the function executes again and calculates a new result

```
function A → call function A → store result → Cache
                                                 │
             call function A again ─┬─ SAME inputs → cached result
                                    └─ NEW inputs  → new calculated result
```

**In React:**

| Tool | Memoizes |
|---|---|
| `memo` | **Components** |
| `useMemo` | **Objects** |
| `useCallback` | **Functions** |

Goals: 1️⃣ **prevent wasted renders**, 2️⃣ **improve app speed/responsiveness**

### The `memo` function

- 👉 Used to create a **memoized component**: one that will **not re-render when its parent re-renders**, as long as the **props stay the same between renders**
  - Same idea as memoization: **props are the inputs**, **re-rendering is calling the function again**

| ⛔ Regular behavior (no `memo`) | ✅ Memoized child with `memo` |
|---|---|
| Component re-renders → **child re-renders** | Component re-renders + **same props** → memoized child does **NOT** re-render |
| | Component re-renders + **new props** → memoized child **re-renders** (to show the new data) |

- 🚨 **Only affects props!** A memoized component **still re-renders** when its **own state changes** or when a **context it's subscribed to changes** (it has new data to show)

### When to use it

- 👉 Only makes sense when the component is **heavy** (slow rendering, visible lag), **re-renders often**, and does so **with the same props**
- ❌ **Don't memo every component:**
  - If props are **usually different** between renders → `memo` has **no effect**
  - Wasted renders only matter when they're **too frequent** or the component is **slow** → for a component that re-renders **rarely** or is **lightweight**, memoizing brings **no benefit**

## `memo` in Practice

Setup: the **original (prop-drilling, no context) `App.js`** from the starter files, saved as **`App-memo.js`** and imported in `index.js`. `Archive` gets a `show` prop (default `false`) instead of `onAddPost`, and the "Add as new post" button is removed.

### The problem: a slow `Archive`

- `Archive` creates **30,000 random posts** once (lower the `length` if your machine struggles) and renders them only when opened
- Opening it is slow (**unavoidable**: it's a huge list), but with it open, **typing in the search bar lags ~½ second per keystroke**
- Profiler: first keystroke (archive closed) → everything ~1–3 ms. With the archive open, `Archive` takes **~131 ms** per keystroke (rendering only; painting takes longer)
- Why: `searchQuery` lives in **`App`** → every keystroke re-renders `App` → **all children re-render, including `Archive`**. It's so slow the other components barely show in the flamegraph (use the **Ranked** chart)
- 👉 `Archive` is a **perfect candidate** for memoization: **heavy**, **re-renders often**, and **with the same props** (`show` is always `false`)

### The fix: wrap it in `memo`

```jsx
import { memo, useEffect, useState } from "react";

const Archive = memo(function Archive({ show }) {
  // ...
});
```

- `memo(Component)` **returns a new, memoized component**, which we store in a variable (here also called `Archive`)
- The inner function can stay **named** (or be anonymous)
- Result:
  - **Opening** the archive is **just as slow**: that's a **state update**, and memo **only affects props**
  - **Typing** with the archive open is **instant**: the Profiler shows `Archive` **did not render (memo)**, since its props didn't change
  - Same for clicking the dark mode button (also re-renders `App`)

### Breaking memo: passing an object

```jsx
const archiveOptions = {
  show: false,
  title: `Post archive in addition to ${posts.length} main posts`,
};

<Archive archiveOptions={archiveOptions} />
```

```jsx
const Archive = memo(function Archive({ archiveOptions }) {
  const [showArchive, setShowArchive] = useState(archiveOptions.show);
  // ...
  <h2>{archiveOptions.title}</h2>
});
```

- 🚨 Typing is **slow again**: `Archive` **re-renders** even though it's memoized and the object **looks** the same. Why and how to fix it → next lecture

## Understanding `useMemo` and `useCallback`

### An issue with `memo`

```
In React, everything is RE-CREATED ON EVERY RENDER (including objects and functions)
        ↓
In JavaScript, two objects or functions that look the same ARE ACTUALLY DIFFERENT ({} != {})
        ↓ THEREFORE
If objects or functions are passed as props, the child sees them as NEW PROPS ON EACH RE-RENDER
        ↓
If props are different between re-renders, memo WILL NOT WORK
        ↓ SOLUTION
Memoize objects and functions to make them STABLE (preserved) between re-renders
(memoized {} == memoized {})
```

- 👉 A memoized component that receives **objects or functions as props** will **always re-render anyway**, even when they look exactly the same

### Two new hooks: `useMemo` and `useCallback`

- 👉 Used to memoize **values** (`useMemo`) and **functions** (`useCallback`) **between renders**
  - `useCallback` is just a **special case of `useMemo`**
- Values passed in are **stored in memory ("cached")** and **returned in subsequent re-renders, as long as the dependencies ("inputs") stay the same**
- They have a **dependency array** (like `useEffect`): whenever **one dependency changes**, the value is **re-created**
  - Same idea as `memo`, where the component re-renders when props change. Different thing memoized, different way of specifying inputs

| ⛔ Regular behavior (no `useMemo`) | ✅ Memoizing a value with `useMemo` |
|---|---|
| Component re-renders → **new value** | Component re-renders + **same deps** → **cached value is returned**, NO new value (stable) |
| | Component re-renders + **deps change** → **new value** (as if never memoized) |

### Three big use cases

1. **Memoizing props to prevent wasted renders** (together with `memo`). The biggest use case
2. **Memoizing values to avoid expensive re-calculations on every render** (e.g. derived state computed from a 100,000-item array)
3. **Memoizing values used in the dependency array of another hook** (e.g. to **avoid infinite `useEffect` loops**)

- 🚨 **Only use them for one of the three use cases!** Don't memoize every object and function everywhere
