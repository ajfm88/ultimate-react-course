## Challenge: Understand "The Atomic Blog" App

👉 Take over a teammate's project: study the **code** and **data flow** on your own. Created with **Create React App** (`npm install`, `npm start`).

### Component tree

```
App
├── button (fake dark mode)
├── Header
│   ├── Results
│   └── SearchPosts
├── Main
│   ├── FormAddPost
│   └── Posts
│       └── List
├── Archive
└── Footer
```

### State

| State                  | Lives in      | Purpose                                               |
| ---------------------- | ------------- | ----------------------------------------------------- |
| `posts`                | `App`         | 30 random posts (lazy initial state)                  |
| `searchQuery`          | `App`         | Search input value                                    |
| `isFakeDark`           | `App`         | Toggles `fake-dark-mode` class on `<html>` via effect |
| `title`, `body`        | `FormAddPost` | Controlled form fields                                |
| `posts`, `showArchive` | `Archive`     | 10,000 posts (created once), show/hide list           |

- `searchedPosts` is **derived state**: `posts` filtered by `searchQuery`

### Data flow (🚨 prop drilling, on purpose)

- `searchedPosts`: `App` → `Header` → `Results`
- `searchedPosts`: `App` → `Main` → `Posts` → `List`
- `searchQuery` + `setSearchQuery`: `App` → `Header` → `SearchPosts`
- `onAddPost`: `App` → `Main` → `FormAddPost`, and `App` → `Archive`
- `onClearPosts`: `App` → `Header`

## A Solution to Prop Drilling

👉 **Task:** pass state (`count`) into multiple **deeply nested** child components

```
        App  ← count
      ┌──┴──┐
      A     C
      │   ┌─┴─┐
     B*   D   E
              │
             F*      * need count
```

| 💡 Solution 1: passing props        | ✅ Solution 2: Context API            |
| ----------------------------------- | ------------------------------------- |
| `App → A → B` and `App → C → E → F` | `B` and `F` read `count` **directly** |
| ⛔ **Problem: "prop drilling"**     | 👍 **Read state from everywhere**     |

> 👋 Remember that a good solution to "prop drilling" is **better component composition** (see "Thinking in React"). It isn't always possible, though.

## What Is the Context API?

- 👉 System to pass data throughout the app **without manually passing props** down the tree
- 👉 Allows us to **"broadcast" global state** to the entire app

1. **Provider:** special React component that gives all child components access to `value`. Can sit anywhere in the tree, but commonly at the top
2. **`value`:** data we want to make available (usually **state and functions**)
3. **Consumers:** all components that **read** (subscribe to) the provided context `value`; as many as we want

```
Provider  ← value
   │
  App  →  ...  →  B (consumer), F (consumer)
```

### A new way of re-rendering components

```
value is updated  →  all consumers re-render
```

- A component instance now re-renders on **state updates** and also on updates to a **context it subscribes to**
- We can create **as many contexts as we want**, placed **anywhere** in the tree

## Thinking In React: Advanced State Management

- 🏠 **State management:** giving each piece of state the **right home**
- ✅ Covered before ("Fundamentals of State Management"): **when** to use state, and **local vs. global** state. That flowchart for when/where to create state is still valid
- 👉 New here: **UI vs. remote** state, and **where to place** each piece of state

### Types of state

**1️⃣ State accessibility**

| 🏠 Local state | 🌍 Global state |
|---|---|
| Needed only by **one or few components** | Might be needed by **many components** |
| Only accessible in **component and child components** | Accessible to **every component** in the app |

> 👉 Trick: *"If this component was rendered **twice**, should a state update in one of them reflect in the other one?"* **No** → local state. **Yes** → global state.

**2️⃣ State domain**

| 🌐 Remote state | 🪄 UI state |
|---|---|
| All application data **loaded from a remote server** (API) | **Everything else** 😅 |
| Usually **asynchronous** | Theme, list filters, form data, open panels, etc. |
| Needs **re-fetching + updating** | Usually **synchronous** and stored **in the application** |

- 🚨 Always know which one you're dealing with: they're **managed in completely different ways**
- **Remote state** in large apps should be **cached, revalidated**, etc. → needs **specialized tools**
- **UI state** doesn't touch a server → easy with tools we know (`useState`, `useReducer`)

### State placement options

| 🤔 Where to place state? | Tools | When to use? |
|---|---|---|
| 🏠 **Local component** | `useState`, `useReducer`, or `useRef` | Local state |
| 👨‍👩‍👧 **Parent component** | `useState`, `useReducer`, or `useRef` | **Lifting up** state |
| 🌐 **Context** | **Context API** + `useState` or `useReducer` | Global state (**preferably UI state**) |
| 🗃️ **3rd-party library** | Redux, React Query, SWR, Zustand, etc. | Global state (remote or UI) |
| 📍 **URL** | React Router | Global state, passing between pages |
| 👩‍💻 **Browser** | Local storage, session storage, etc. | Storing data in user's browser |

- A **ref** counts as state even though it **doesn't re-render** the component; same for **browser storage**
- ☝️ **Context doesn't manage state on its own**: `useState`/`useReducer` still create and update it; context just **gives the tree access** to it
- Context is **best suited for UI state**, not necessarily remote state (especially in bigger apps)
- Third-party libraries: some suit **global remote state**, some **global UI state**, some both
- URL: global state that should be **shareable/bookmarkable**, or passed between pages

### State management tool options

🤔 *How to manage different types of state in practice?*

| | 🏠 Local state | 🌍 Global state |
|---|---|---|
| 🪄 **UI state** | `useState`, `useReducer`, `useRef` | Context API + `useState`/`useReducer`; Redux, Zustand, Recoil, etc.; React Router |
| 🌐 **Remote state** | `fetch` + `useEffect` + `useState`/`useReducer` (**mostly in small applications**) | Context API + `useState`/`useReducer`; Redux, Zustand, Recoil, etc.; **React Query, SWR, RTK Query** |

- **Local remote state:** what we've done so far (fetch in an effect, store as state). Fine for **small apps**; in **bigger apps, treat all remote state as global**
- **Global remote state:** general solution (Context API, Redux) **or** a tool **highly specialized in remote state** (**React Query, SWR, RTK Query**), with built-in **caching** and **automatic re-fetching** for its async nature
  - 👉 Recommended; **React Query** is covered in depth in the next project
- **Global UI state:** **Context API + `useState`/`useReducer`** is a great tool; for **more performance**, a library like **Redux** (covered later in this section, along with Redux vs. Context)
