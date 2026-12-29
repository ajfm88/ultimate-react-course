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
