# Part 1: Foundation

> **Goal:** Set up your environment and learn the core concepts needed for the project.

---

## Chapter 1: Your Development Environment

### Learning Objectives
- Install Node.js and npm
- Set up a modern editor
- Understand the project skeleton

### Installing Node.js

```bash
# macOS (Homebrew)
brew install node

# Verify
node --version   # v18+ 
npm --version    # 9+
```

### Editor Setup

VS Code with these extensions:

- **Tailwind CSS IntelliSense** — autocomplete for utility classes
- **ESLint** — catch errors early
- **Prettier** — consistent formatting

### Project Skeleton

```bash
# Clone the reference project
git clone https://github.com/Anil-matcha/Open-Generative-AI.git
cd Open-Generative-AI

# Install dependencies
npm install

# Start development server
npm run dev
# → http://localhost:3000
```

### What You'll See

The app opens at `/studio` — the main media generation interface. You'll see tabs for Image, Video, Cinema, Lip Sync, and more.

### Summary

Node 18+, npm, and VS Code are all you need. The project already has everything wired up — your job is to understand how it works.

### Try It

1. Open `http://localhost:3000/studio` in your browser
2. Click through each tab to see what exists
3. Check the browser DevTools console for any errors

---

## Chapter 2: Next.js 15 Essentials

### Learning Objectives
- Understand the App Router
- Learn server vs client components
- Set up routing for the studio

### App Router

Next.js 15 uses the **App Router** — file-system based routing under the `app/` directory:

```
app/
├── layout.js       # Root layout (wraps all pages)
├── page.js         # Root page → redirects to /studio
├── studio/
│   └── [[...slug]]/page.js  # Studio catch-all route
├── agents/
│   ├── layout.js
│   ├── page.js
│   ├── create/page.js
│   └── [agent_id]/page.js
└── api/
    └── v1/
        └── [[...path]]/route.js  # API proxy
```

### Root Layout

```javascript
// app/layout.js
import { Inter } from "next/font/google";
import "./globals.css";

const inter = Inter({ subsets: ["latin"] });

export const metadata = {
  title: "Open Generative AI",
  description: "AI Image & Video Generation Studio",
};

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body className={inter.className}>{children}</body>
    </html>
  );
}
```

### Server vs Client Components

- **Server Components** (default) — fetch data, access files, stay on server
- **Client Components** (`"use client"`) — use state, effects, browser APIs

The studio uses `"use client"` because it handles real-time state:

```javascript
// components/StandaloneShell.js
"use client";

import { useState, useEffect } from "react";

export default function StandaloneShell({ children }) {
  const [apiKey, setApiKey] = useState(null);

  useEffect(() => {
    const key = localStorage.getItem("muapi_key");
    setApiKey(key);
  }, []);

  return <div>{children}</div>;
}
```

### Catch-All Routes

The studio uses `[[...slug]]` — an optional catch-all route:

```javascript
// app/studio/[[...slug]]/page.js
export default function StudioPage({ params }) {
  // params.slug = ["image"] or undefined
  return <StandaloneShell />;
}
```

This lets the React client-side handle all sub-navigation without server roundtrips.

### Summary

Next.js App Router gives us file-system routing, server/client component boundaries, and catch-all routes for SPA-like experiences within a SSR framework.

### Try It

1. Create a new route `app/about/page.js` with basic content
2. Navigate to `/about` in the browser
3. Add a `"use client"` directive and use `useState`

---

## Chapter 3: React 19 for the Studio

### Learning Objectives
- Understand hooks used in the studio
- Manage state across components
- Handle side effects for API calls

### Key React Hooks

```javascript
// State management
const [activeTab, setActiveTab] = useState("image");
const [images, setImages] = useState([]);

// Side effects (API calls, localStorage)
useEffect(() => {
  const saved = localStorage.getItem("history");
  if (saved) setImages(JSON.parse(saved));
}, []);

// Memoized values
const filteredModels = useMemo(() => {
  return models.filter(m => m.family === activeTab);
}, [models, activeTab]);

// Callback stability
const handleGenerate = useCallback(async (prompt) => {
  const result = await api.generateImage(prompt);
  setImages(prev => [result, ...prev]);
}, []);
```

### Component Composition

The studio uses composition over inheritance:

```javascript
function StandaloneShell() {
  const [tab, setTab] = useState("image");

  return (
    <div>
      <Header activeTab={tab} onTabChange={setTab} />
      <main>
        {tab === "image" && <ImageStudio />}
        {tab === "video" && <VideoStudio />}
        {tab === "cinema" && <CinemaStudio />}
        {tab === "lipsync" && <LipSyncStudio />}
      </main>
    </div>
  );
}
```

### API Key Flow

```javascript
// App-level state
const [apiKey, setApiKey] = useState(() => {
  if (typeof window !== "undefined") {
    return localStorage.getItem("muapi_key");
  }
  return null;
});

// Share via context or props
<ApiKeyModal
  open={!apiKey}
  onSubmit={(key) => {
    localStorage.setItem("muapi_key", key);
    setApiKey(key);
  }}
/>
```

### Summary

React 19 with hooks gives the studio a clean state management pattern. `useState` for UI state, `useEffect` for side effects, and `useCallback` for stable function references.

### Try It

1. Add a theme toggle (light/dark) using `useState`
2. Persist the theme in `localStorage`
3. Add a `useMemo` that counts active models
