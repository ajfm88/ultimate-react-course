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
