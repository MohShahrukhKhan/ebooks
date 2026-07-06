# Part 2: Core Architecture

> **Goal:** Understand the monorepo structure, routing, layouts, and API proxy.

---

## Chapter 4: Monorepo with npm Workspaces

### Learning Objectives
- Understand monorepo structure
- Configure npm workspaces
- Share code between packages

### Why a Monorepo?

The project has multiple deployable targets:
- **Next.js web app** — full studio experience
- **Vite standalone app** — lightweight browser version
- **Electron desktop app** — native desktop distribution

All three share core logic (model catalog, API client, UI components). A monorepo avoids duplication.

### Workspace Configuration

```json
// package.json
{
  "name": "open-generative-ai",
  "private": true,
  "workspaces": [
    "packages/*"
  ],
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "vite:dev": "vite",
    "vite:build": "vite build",
    "electron:dev": "concurrently \"vite\" \"wait-on http://localhost:5173 && electron .\""
  }
}
```

### Workspace Packages

```
packages/
├── studio/           # Core UI components (consumed by Next.js)
├── Vibe-Workflow/    # Workflow builder
├── Open-Poe-AI/      # AI agent system
└── Open-AI-Design-Agent/  # Design agent
```

These are git **submodules** — separate repositories linked into the monorepo.

### Importing from Workspaces

```javascript
// In the Next.js app, import from workspace
import { ImageStudio } from "studio";

// Each workspace has its own package.json
// packages/studio/package.json:
{
  "name": "studio",
  "version": "1.0.0",
  "main": "src/index.js",
  "exports": {
    ".": "./src/index.js",
    "./models": "./src/models.js"
  }
}
```

### Summary

npm workspaces let the project share code across web and desktop targets. The `packages/studio` workspace is the core — consumed by both Next.js and Vite builds.

### Try It

1. Run `npm ls` to see the workspace dependency tree
2. Add a new workspace package `packages/utils/`
3. Import it in the studio

---

## Chapter 5: App Router and Layouts

### Learning Objectives
- Implement nested layouts
- Handle authentication state
- Route between studio sections

### Nested Layouts

```javascript
// app/layout.js — Root layout
export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body className={inter.className}>{children}</body>
    </html>
  );
}

// app/agents/layout.js — Agents sub-layout
export default function AgentsLayout({ children }) {
  return (
    <div className="min-h-screen bg-black text-white">
      {children}
    </div>
  );
}
```

The agents section has a dark full-screen layout while the studio uses the default layout.

### Studio Shell

The main studio component is `StandaloneShell`:

```javascript
// components/StandaloneShell.js
"use client";

import { useState, useEffect } from "react";

const TABS = [
  "image", "video", "cinema", "lipsync", "audio",
  "clipping", "vibemotion", "bodyswap", "marketing",
  "workflow", "agents", "designagent", "apps",
];

export default function StandaloneShell() {
  const [activeTab, setActiveTab] = useState("image");
  const [apiKey, setApiKey] = useState(null);

  useEffect(() => {
    const key = localStorage.getItem("muapi_key") || 
                window.__MUAPI_KEY__;
    if (key) {
      setApiKey(key);
      document.cookie = `muapi_key=${key}; path=/; max-age=86400`;
    }
  }, []);

  if (!apiKey) {
    return <ApiKeyModal onSubmit={setApiKey} />;
  }

  return (
    <div className="flex flex-col h-screen">
      <Header activeTab={activeTab} onTabChange={setActiveTab} />
      <StudioContent tab={activeTab} apiKey={apiKey} />
    </div>
  );
}
```

### Dynamic Component Loading

```javascript
function StudioContent({ tab, apiKey }) {
  const components = {
    image: ImageStudio,
    video: VideoStudio,
    cinema: CinemaStudio,
    lipsync: LipSyncStudio,
  };

  const Component = components[tab] || ImageStudio;
  return <Component apiKey={apiKey} />;
}
```

### Summary

Nested layouts provide section-specific styling. The `StandaloneShell` is the single entry point for all studio features, using tab-based navigation to switch between studios.

### Try It

1. Add a new tab for "audio" in the TABS array
2. Create a placeholder `AudioStudio` component
3. Add a custom layout for the audio section

---

## Chapter 6: Middleware and API Proxy

### Learning Objectives
- Understand Next.js middleware
- Proxy API requests to Muapi.ai
- Handle special routes

### The Proxy Pattern

The browser cannot call `api.muapi.ai` directly due to CORS. Instead, the Next.js server proxies all API requests:

```javascript
// middleware.js
import { NextResponse } from "next/server";

export function middleware(request) {
  const url = request.nextUrl.clone();
  const { pathname } = url;

  // Special routes handled by Next.js route handlers
  const specialRoutes = [
    "/api/creative-agent",
    "/api/v1/get_upload_url",
    "/api/upload-binary",
  ];

  if (specialRoutes.some(r => pathname.startsWith(r))) {
    return NextResponse.next();
  }

  // Proxy to Muapi.ai
  if (pathname.startsWith("/api/")) {
    const targetUrl = pathname.replace("/api", "https://api.muapi.ai");
    return NextResponse.rewrite(new URL(targetUrl));
  }

  return NextResponse.next();
}

export const config = {
  matcher: "/api/:path*",
};
```

### Route Handler Proxy

For routes that need custom logic (like injecting API keys):

```javascript
// app/api/v1/[[...path]]/route.js
export async function POST(request, { params }) {
  const path = params.path?.join("/") || "";
  const apiKey = request.headers.get("x-api-key") ||
                 request.cookies.get("muapi_key")?.value;

  const body = await request.json();
  
  const response = await fetch(
    `https://api.muapi.ai/api/v1/${path}`,
    {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "x-api-key": apiKey,
      },
      body: JSON.stringify(body),
    }
  );

  const data = await response.json();
  return Response.json(data, { status: response.status });
}
```

### Upload Proxy

File uploads bypass the middleware because they need multipart handling:

```javascript
// app/api/v1/get_upload_url/route.js
export async function GET(request) {
  const apiKey = request.headers.get("x-api-key");
  
  const response = await fetch(
    "https://api.muapi.ai/api/v1/get_upload_url",
    { headers: { "x-api-key": apiKey } }
  );
  
  const data = await response.json();
  return Response.json(data);
}

// app/api/upload-binary/route.js
export async function POST(request) {
  const formData = await request.formData();
  const url = formData.get("url");
  
  const response = await fetch(url, {
    method: "PUT",
    body: formData.get("file"),
    headers: { "Content-Type": "application/octet-stream" },
  });
  
  return Response.json({ success: response.ok });
}
```

### Summary

The middleware proxies API requests to Muapi.ai, handling CORS on the server side. Special routes like file uploads use Next.js route handlers for custom logic.

### Try It

1. Add a new special route for `/api/v1/models`
2. Implement a caching layer for model catalog responses
3. Add request logging to the middleware
