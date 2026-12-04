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
