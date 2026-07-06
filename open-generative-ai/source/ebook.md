---
title: "Open Generative AI: Build a Complete AI Media Generation Studio From Scratch"
subtitle: "A Hands-On Guide to Next.js, React, AI Models, and Full-Stack Creative Tools"
author: "Moh Shahrukh Khan"
date: "2026"
---

# Open Generative AI: Build a Complete AI Media Generation Studio From Scratch

> **Subtitle:** A Hands-On Guide to Next.js, React, AI Models, and Full-Stack Creative Tools
>
> **Author:** Moh Shahrukh Khan

**GitHub:** [github.com/mohShahrukhKhan](https://github.com/mohShahrukhKhan)

---

## Who This Book Is For

This book is for developers who want to learn modern full-stack JavaScript by building a real, working AI media generation platform. You should know basic JavaScript syntax (variables, functions, async/await, imports) but nothing more. Every other concept — Next.js, React, AI API integration, file uploads, desktop packaging — is taught from first principles.

If you have never built a complete web application before, this book will take you from zero to a production-ready, desktop-deployable AI studio.

## What You'll Build

By the end of this book, you will have built **Open Generative AI** — a complete AI media generation platform that:

- **Generates images** from text prompts using 50+ models (Flux, Midjourney, SDXL, Ideogram)
- **Generates videos** from text, images, or existing videos (Kling, Veo, Sora, Seedance)
- **Applies cinematic effects** with virtual camera controls
- **Generates lip-sync talking videos** from a portrait photo and audio
- **Runs AI agents** that can execute multi-step creative workflows
- **Packages as a desktop app** with Electron
- **Supports both cloud API and local model inference**

## Prerequisites

| Requirement | Minimum Version |
|---|---|
| Node.js | 18+ |
| npm | 9+ |
| Operating System | macOS, Windows, or Linux |
| Modern Browser | Chrome, Firefox, or Edge |

No prior knowledge of Next.js, React, AI APIs, or Electron is required.

## How to Read This Book

This book is structured as a **sequential learning path**. Each chapter builds on the previous one.

```
Part 1: Foundation → Part 2: Core Architecture → Part 3: AI Integration
    → Part 4: Image Studio → Part 5: Video Studio → Part 6: Advanced Studios
    → Part 7: AI Agents → Part 8: Desktop → Part 9: Testing & Deployment
```

Each technical chapter follows this pattern:

1. **Concept** — What we're building and why
2. **Code** — Working implementation with explanations
3. **Try It** — Exercises to reinforce learning

## Credits

The source code examples are based on [Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI) by Anil Matcha ([MIT License](./LICENSE)).

The ebook content (writing, structure, explanations, exercises) is original work by Moh Shahrukh Khan.

---

## Table of Contents

**Part 1: Foundation**
- Chapter 1: Your Development Environment
- Chapter 2: Next.js 15 Essentials
- Chapter 3: React 19 for the Studio

**Part 2: Core Architecture**
- Chapter 4: Monorepo with npm Workspaces
- Chapter 5: App Router and Layouts
- Chapter 6: Middleware and API Proxy

**Part 3: AI Model Integration**
- Chapter 7: The Muapi Client
- Chapter 8: Model Catalog System
- Chapter 9: Poll-Based Generation Pattern
- Chapter 10: File Uploads and S3 Proxy

**Part 4: Image Generation Studio**
- Chapter 11: Text-to-Image
- Chapter 12: Image-to-Image
- Chapter 13: Parameters and Controls

**Part 5: Video Generation Studio**
- Chapter 14: Text-to-Video
- Chapter 15: Image-to-Video
- Chapter 16: Video-to-Video

**Part 6: Advanced Studios**
- Chapter 17: Cinema Studio with Camera Controls
- Chapter 18: Lip Sync Studio
- Chapter 19: Audio and Marketing Studios

**Part 7: AI Agents and Workflows**
- Chapter 20: Agent Architecture
- Chapter 21: Conversation System
- Chapter 22: Workflow Builder

**Part 8: Desktop and Distribution**
- Chapter 23: Electron Desktop Shell
- Chapter 24: Local Model Inference
- Chapter 25: Vite Standalone Build

**Part 9: Testing and Deployment**
- Chapter 26: Testing with Jest
- Chapter 27: Docker Deployment
- Chapter 28: CI/CD Pipeline

**Appendices**
- Appendix A: Full Dependency List
- Appendix B: API Reference
- Appendix C: Model Catalog
- Glossary
- Index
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
# Part 3: AI Model Integration

> **Goal:** Build the API client, model catalog, and generation pattern that powers all studios.

---

## Chapter 7: The Muapi Client

### Learning Objectives
- Build a reusable API client
- Handle authentication
- Implement retry logic

### The MuapiClient Class

```javascript
// src/lib/muapi.js
export class MuapiClient {
  constructor(apiKey, baseUrl = "https://api.muapi.ai") {
    this.apiKey = apiKey;
    this.baseUrl = baseUrl;
  }

  async generateImage(params) {
    return this._callEndpoint(params.endpoint, {
      prompt: params.prompt,
      aspect_ratio: params.aspectRatio,
      negative_prompt: params.negativePrompt,
      guidance_scale: params.guidanceScale,
      num_outputs: params.batchCount,
    });
  }

  async generateVideo(params) {
    return this._callEndpoint(params.endpoint, {
      prompt: params.prompt,
      duration: params.duration,
      resolution: params.resolution,
    });
  }

  async generateI2V(params) {
    return this._callEndpoint(params.endpoint, {
      prompt: params.prompt,
      image_url: params.imageUrl,
      end_image_url: params.endImageUrl,
    });
  }

  async processLipSync(params) {
    return this._callEndpoint(params.endpoint, {
      image_url: params.imageUrl,
      video_url: params.videoUrl,
      audio_url: params.audioUrl,
    });
  }

  async uploadFile(file) {
    const formData = new FormData();
    formData.append("file", file);

    const response = await fetch(`${this.baseUrl}/api/v1/upload_file`, {
      method: "POST",
      headers: { "x-api-key": this.apiKey },
      body: formData,
    });

    if (!response.ok) throw new Error("Upload failed");
    return response.json();
  }

  async _callEndpoint(endpoint, payload) {
    const response = await fetch(
      `${this.baseUrl}/api/v1/${endpoint}`,
      {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          "x-api-key": this.apiKey,
        },
        body: JSON.stringify(payload),
      }
    );

    if (response.status === 401) {
      throw new Error("Invalid API key");
    }
    if (response.status === 429) {
      throw new Error("Rate limited");
    }
    if (!response.ok) {
      throw new Error(`API error: ${response.status}`);
    }

    const data = await response.json();
    return { requestId: data.id, ...data };
  }
}
```

### Polling for Results

```javascript
async pollResult(requestId, maxAttempts = 60, interval = 2000) {
  for (let i = 0; i < maxAttempts; i++) {
    const response = await fetch(
      `${this.baseUrl}/api/v1/predictions/${requestId}/result`,
      { headers: { "x-api-key": this.apiKey } }
    );

    if (response.status === 200) {
      const data = await response.json();
      if (data.output) {
        return data;
      }
    }

    await new Promise(r => setTimeout(r, interval));
  }

  throw new Error("Generation timed out");
}
```

### Full Generation Flow

```javascript
async function generateWithPolling(params) {
  const client = new MuapiClient(apiKey);

  // Step 1: Submit generation
  const { requestId } = await client.generateImage(params);
  
  // Step 2: Update UI with pending state
  onPending(requestId);

  // Step 3: Poll for result (up to 2 min for images)
  const result = await client.pollResult(requestId, 60, 2000);

  // Step 4: Return result URL
  return result.output;
}
```

### Summary

The MuapiClient wraps all API interactions. The POST + poll pattern is consistent across all generation types — images, videos, and lip sync.

### Try It

1. Add a `cancelGeneration(requestId)` method
2. Implement exponential backoff instead of fixed interval
3. Add progress tracking (some endpoints return percentage)

---

## Chapter 8: Model Catalog System

### Learning Objectives
- Structure model definitions
- Filter models by capability
- Handle model-specific parameters

### Model Data Structure

```javascript
// packages/studio/src/models.js
export const t2iModels = [
  {
    id: "flux-schnell",
    name: "Flux Schnell",
    endpoint: "flux-schnell",
    family: "image",
    inputs: {
      aspect_ratio: [
        "1:1", "16:9", "9:16", "4:3", "3:2", "2:3",
      ],
    },
    provider: "api",
  },
  {
    id: "midjourney-6",
    name: "Midjourney 6",
    endpoint: "midjourney-6",
    family: "image",
    inputs: {
      aspect_ratio: ["1:1", "16:9", "9:16", "4:3", "3:2"],
      quality: ["standard", "hd"],
    },
    provider: "api",
  },
];

export const t2vModels = [
  {
    id: "kling-1.6",
    name: "Kling 1.6",
    endpoint: "kling-1.6",
    family: "video",
    inputs: {
      duration: [5, 10],
      resolution: ["720p", "1080p"],
    },
  },
];
```

### Model Registry

```javascript
// src/lib/models.js
import { t2iModels, i2iModels, t2vModels, i2vModels, v2vModels, lipsyncModels } from "studio/models";

export function getAllModels() {
  return [
    ...t2iModels, ...i2iModels, ...t2vModels, 
    ...i2vModels, ...v2vModels, ...lipsyncModels,
  ];
}

export function getModelsByFamily(family) {
  return getAllModels().filter(m => m.family === family);
}

export function getModelById(id) {
  return getAllModels().find(m => m.id === id);
}

export function getModelEndpoint(id) {
  const model = getModelById(id);
  return model?.endpoint;
}
```

### Dynamic Params UI

```javascript
function ModelParams({ model, onChange }) {
  const inputs = model.inputs || {};

  return (
    <div className="space-y-4">
      {inputs.aspect_ratio && (
        <select onChange={e => onChange("aspectRatio", e.target.value)}>
          {inputs.aspect_ratio.map(ratio => (
            <option key={ratio} value={ratio}>{ratio}</option>
          ))}
        </select>
      )}

      {inputs.duration && (
        <input type="range" min={Math.min(...inputs.duration)}
               max={Math.max(...inputs.duration)}
               onChange={e => onChange("duration", Number(e.target.value))} />
      )}

      {inputs.resolution && (
        <select onChange={e => onChange("resolution", e.target.value)}>
          {inputs.resolution.map(res => (
            <option key={res} value={res}>{res}</option>
          ))}
        </select>
      )}
    </div>
  );
}
```

### Summary

The model catalog is a data-driven system. Each model definition includes its endpoint, supported params, and family. The UI renders dynamic controls based on each model's input schema.

### Try It

1. Add a `lora_models` field to model definitions
2. Implement a search/filter bar for the model selector
3. Add a "favorites" system to save preferred models

---

## Chapter 9: Poll-Based Generation Pattern

### Learning Objectives
- Implement the POST + poll pattern
- Handle timeouts and retries
- Track pending jobs across page reloads

### The Standard Pattern

Every generation follows the same flow:

```
Submit (POST /api/v1/{endpoint})
    ↓
Receive { id: "request_id" }
    ↓
Poll every 2s (GET /api/v1/predictions/{id}/result)
    ↓
Receive { output: "url", status: "completed" }
    ↓
Display result
```

### Job Recovery

```javascript
// src/lib/pendingJobs.js
const STORAGE_KEY = "pending_generations";

export function savePendingJob(job) {
  const jobs = getPendingJobs();
  jobs.push({
    ...job,
    timestamp: Date.now(),
  });
  localStorage.setItem(STORAGE_KEY, JSON.stringify(jobs));
}

export function getPendingJobs() {
  try {
    return JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");
  } catch {
    return [];
  }
}

export function removePendingJob(requestId) {
  const jobs = getPendingJobs().filter(j => j.requestId !== requestId);
  localStorage.setItem(STORAGE_KEY, JSON.stringify(jobs));
}
```

### Recovery on Page Load

```javascript
useEffect(() => {
  const pending = getPendingJobs();
  
  pending.forEach(job => {
    pollResult(job.requestId)
      .then(result => {
        removePendingJob(job.requestId);
        addToHistory(result);
      })
      .catch(() => {
        // Keep in pending for retry
      });
  });
}, []);
```

### Summary

The POST + poll pattern is consistent across all generation types. Job persistence in localStorage ensures pending jobs survive page refreshes.

### Try It

1. Add a "pending jobs" indicator in the header
2. Implement a retry button for failed jobs
3. Add max age (24h) for stale pending jobs

---

## Chapter 10: File Uploads and S3 Proxy

### Learning Objectives
- Handle file uploads
- Implement S3 proxy for CORS safety
- Manage upload history

### Upload Flow

```
Browser → Next.js (get_upload_url) → Muapi API → S3 presigned URL
    ↓
Browser → Next.js (upload-binary) → S3 (direct PUT)
```

### Getting an Upload URL

```javascript
// app/api/v1/get_upload_url/route.js
export async function GET(request) {
  const apiKey = request.headers.get("x-api-key");
  
  const response = await fetch(
    "https://api.muapi.ai/api/v1/get_upload_url",
    { headers: { "x-api-key": apiKey } }
  );

  if (!response.ok) {
    return Response.json(
      { error: "Failed to get upload URL" },
      { status: response.status }
    );
  }

  const data = await response.json();
  return Response.json(data);
}
```

### Binary Upload

```javascript
// app/api/upload-binary/route.js
export async function POST(request) {
  const formData = await request.formData();
  const file = formData.get("file");
  const url = formData.get("url");

  const response = await fetch(url, {
    method: "PUT",
    body: file,
    headers: { "Content-Type": "application/octet-stream" },
  });

  if (!response.ok) {
    return Response.json(
      { error: "Upload failed" },
      { status: response.status }
    );
  }

  return Response.json({ success: true });
}
```

### Upload History

```javascript
// src/lib/uploadHistory.js
const HISTORY_KEY = "upload_history";
const MAX_HISTORY = 20;

export function saveToHistory(item) {
  const history = getHistory();
  history.unshift({
    ...item,
    id: Date.now(),
    timestamp: new Date().toISOString(),
  });
  
  if (history.length > MAX_HISTORY) {
    history.length = MAX_HISTORY;
  }
  
  localStorage.setItem(HISTORY_KEY, JSON.stringify(history));
}

export function getHistory() {
  try {
    return JSON.parse(localStorage.getItem(HISTORY_KEY) || "[]");
  } catch {
    return [];
  }
}
```

### Upload Picker Component

```javascript
function UploadPicker({ onSelect, multiple = false }) {
  const [history, setHistory] = useState([]);

  useEffect(() => {
    setHistory(getHistory());
  }, []);

  const handleFile = async (e) => {
    const file = e.target.files[0];
    const url = await uploadFile(file);
    
    saveToHistory({ url, name: file.name, type: file.type });
    onSelect(url);
  };

  return (
    <div>
      <input type="file" onChange={handleFile} accept="image/*,video/*" />
      
      {history.length > 0 && (
        <div className="history-grid">
          {history.map(item => (
            <img key={item.id} src={item.url}
                 onClick={() => onSelect(item.url)}
                 className="w-16 h-16 object-cover cursor-pointer" />
          ))}
        </div>
      )}
    </div>
  );
}
```

### Summary

File uploads go through a two-step process: get a presigned URL from Muapi, then upload directly to S3 through the Next.js proxy. Upload history is persisted in localStorage.

### Try It

1. Add drag-and-drop support
2. Implement image preview before upload
3. Add file type and size validation
# Part 4: Image Generation Studio

> **Goal:** Build the image generation interface with text-to-image and image-to-image capabilities.

---

## Chapter 11: Text-to-Image

### Learning Objectives
- Build the image studio UI
- Implement model selection
- Connect prompt input to generation

### Image Studio Component

```javascript
function ImageStudio({ apiKey }) {
  const [prompt, setPrompt] = useState("");
  const [model, setModel] = useState(t2iModels[0]);
  const [params, setParams] = useState({
    aspectRatio: "1:1",
    negativePrompt: "",
    guidanceScale: 7,
    batchCount: 1,
  });
  const [generating, setGenerating] = useState(false);
  const [results, setResults] = useState([]);

  const handleGenerate = async () => {
    setGenerating(true);
    
    try {
      const client = new MuapiClient(apiKey);
      
      const { requestId } = await client.generateImage({
        endpoint: model.endpoint,
        prompt,
        ...params,
      });

      const result = await client.pollResult(requestId);
      
      setResults(prev => [{
        url: result.output,
        prompt,
        model: model.name,
        timestamp: Date.now(),
      }, ...prev]);
    } catch (err) {
      alert(err.message);
    } finally {
      setGenerating(false);
    }
  };

  return (
    <div className="studio-container">
      <div className="controls-panel">
        <ModelSelector
          models={t2iModels}
          selected={model}
          onSelect={setModel}
        />
        
        <PromptInput
          value={prompt}
          onChange={setPrompt}
          onGenerate={handleGenerate}
          disabled={generating}
        />
        
        <ParamControls
          model={model}
          params={params}
          onChange={setParams}
        />
        
        <button onClick={handleGenerate} disabled={generating || !prompt}>
          {generating ? "Generating..." : "Generate"}
        </button>
      </div>

      <div className="results-panel">
        {results.map((result, i) => (
          <ResultCard key={i} result={result} />
        ))}
      </div>
    </div>
  );
}
```

### Results Display

```javascript
function ResultCard({ result }) {
  return (
    <div className="result-card">
      <img src={result.url} alt={result.prompt} />
      <div className="result-meta">
        <span>{result.model}</span>
        <button onClick={() => navigator.clipboard.writeText(result.url)}>
          Copy URL
        </button>
        <a href={result.url} download>Download</a>
      </div>
    </div>
  );
}
```

### Summary

Text-to-image is the core feature. The user enters a prompt, selects a model, and generates. Results appear in a gallery.

### Try It

1. Add prompt history with quick-repick
2. Add random seed button
3. Implement side-by-side comparison

---

## Chapter 12: Image-to-Image

### Learning Objectives
- Add image upload
- Implement image-to-image pipeline
- Handle reference image parameters

### I2I Studio

```javascript
function ImageToImageStudio({ apiKey }) {
  const [sourceImage, setSourceImage] = useState(null);
  const [prompt, setPrompt] = useState("");
  const [strength, setStrength] = useState(0.8);

  const handleGenerate = async () => {
    const client = new MuapiClient(apiKey);
    
    const { requestId } = await client.generateI2I({
      endpoint: model.endpoint,
      prompt,
      image_url: sourceImage,
      strength,
    });

    const result = await client.pollResult(requestId);
    setResults(prev => [result, ...prev]);
  };

  return (
    <div>
      <UploadPicker onSelect={setSourceImage} />
      
      {sourceImage && (
        <img src={sourceImage} className="preview" />
      )}
      
      <label>
        Influence Strength: {strength.toFixed(1)}
        <input type="range" min={0} max={1} step={0.1}
               value={strength} onChange={e => setStrength(+e.target.value)} />
      </label>

      <PromptInput value={prompt} onChange={setPrompt} />
      <button onClick={handleGenerate}>Generate</button>
    </div>
  );
}
```

### Summary

Image-to-image extends the studio with reference images and strength control.

### Try It

1. Add multi-image input (up to 4 reference images)
2. Implement a before/after slider

---

## Chapter 13: Parameters and Controls

### Learning Objectives
- Build dynamic parameter UI
- Support per-model options
- Add quick tools (prompt enhancer)

### Parameter Controls

```javascript
function ParamControls({ model, params, onChange }) {
  const inputs = model.inputs || {};

  return (
    <div className="param-grid">
      {inputs.aspect_ratio && (
        <div className="param-group">
          <label>Aspect Ratio</label>
          <div className="btn-group">
            {inputs.aspect_ratio.map(ratio => (
              <button key={ratio}
                      onClick={() => onChange("aspectRatio", ratio)}
                      className={params.aspectRatio === ratio ? "active" : ""}>
                {ratio}
              </button>
            ))}
          </div>
        </div>
      )}

      <div className="param-group">
        <label>Negative Prompt</label>
        <input value={params.negativePrompt}
               onChange={e => onChange("negativePrompt", e.target.value)}
               placeholder="What to avoid..." />
      </div>

      <div className="param-group">
        <label>Guidance Scale: {params.guidanceScale}</label>
        <input type="range" min={1} max={20}
               value={params.guidanceScale}
               onChange={e => onChange("guidanceScale", +e.target.value)} />
      </div>

      <div className="param-group">
        <label>Batch Count: {params.batchCount}</label>
        <input type="range" min={1} max={4}
               value={params.batchCount}
               onChange={e => onChange("batchCount", +e.target.value)} />
      </div>
    </div>
  );
}
```

### Prompt Enhancer

```javascript
function QuickTools({ prompt, onEnhance }) {
  const enhancements = {
    cinematic: "cinematic lighting, deep shadows, anamorphic",
    studio: "studio lighting, softbox, clean background",
    macro: "macro photography, extreme close-up, shallow DOF",
    artistic: "oil painting style, textured brushstrokes",
  };

  return (
    <div className="quick-tools">
      {Object.entries(enhancements).map(([name, tags]) => (
        <button key={name} onClick={() => onEnhance(prompt + ", " + tags)}>
          {name}
        </button>
      ))}
    </div>
  );
}
```

### Summary

Dynamic parameter controls render per-model options. Quick tools help users craft better prompts.

### Try It

1. Add seed control (fixed seed for reproducibility)
2. Implement prompt templates/save system
3. Add LoRA model selection
# Part 5: Video Generation Studio

> **Goal:** Build video generation with text, image, and video-to-video modes.

---

## Chapter 14: Text-to-Video

### Learning Objectives
- Build the video studio UI
- Handle longer polling times
- Display video results

### Video Studio

```javascript
function VideoStudio({ apiKey }) {
  const [prompt, setPrompt] = useState("");
  const [model, setModel] = useState(t2vModels[0]);
  const [params, setParams] = useState({
    duration: 5,
    resolution: "720p",
  });
  const [generating, setGenerating] = useState(false);
  const [results, setResults] = useState([]);

  const handleGenerate = async () => {
    setGenerating(true);
    const client = new MuapiClient(apiKey);

    try {
      const { requestId } = await client.generateVideo({
        endpoint: model.endpoint,
        prompt,
        ...params,
      });

      // Videos take longer — poll up to 30 minutes
      const result = await client.pollResult(requestId, 900, 2000);

      setResults(prev => [{
        url: result.output,
        prompt,
        model: model.name,
      }, ...prev]);
    } catch (err) {
      alert(`Generation failed: ${err.message}`);
    } finally {
      setGenerating(false);
    }
  };

  return (
    <div className="studio-container">
      <div className="controls-panel">
        <ModelSelector models={t2vModels} selected={model}
                       onSelect={setModel} />
        
        <PromptInput value={prompt} onChange={setPrompt} />
        
        <div className="params">
          <label>
            Duration: {params.duration}s
            <input type="range" min={5} max={30} step={5}
                   value={params.duration}
                   onChange={e => setParams(p => ({ ...p, duration: +e.target.value }))} />
          </label>
          
          <label>
            Resolution:
            <select value={params.resolution}
                    onChange={e => setParams(p => ({ ...p, resolution: e.target.value }))}>
              <option value="720p">720p</option>
              <option value="1080p">1080p</option>
            </select>
          </label>
        </div>

        <button onClick={handleGenerate} disabled={generating || !prompt}
                className="generate-btn">
          {generating ? (
            <span className="flex items-center gap-2">
              <Spinner /> Generating... (may take several minutes)
            </span>
          ) : "Generate Video"}
        </button>
      </div>

      <div className="results-panel">
        {results.map((result, i) => (
          <div key={i} className="result-card video">
            <video src={result.url} controls />
            <div className="result-meta">
              <span>{result.model}</span>
              <a href={result.url} download>Download</a>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}
```

### Summary

Video generation follows the same pattern as images but with longer polling (up to 30 minutes). Results display in video players.

### Try It

1. Add a progress bar showing poll attempts
2. Implement video preview on hover
3. Add "Extend" button to continue a previous generation

---

## Chapter 15: Image-to-Video

### Learning Objectives
- Handle image upload for video
- Support start and end frames
- Generate from reference images

```javascript
function ImageToVideoStudio({ apiKey }) {
  const [startImage, setStartImage] = useState(null);
  const [endImage, setEndImage] = useState(null);
  const [prompt, setPrompt] = useState("");

  const handleGenerate = async () => {
    const client = new MuapiClient(apiKey);

    const { requestId } = await client.generateI2V({
      endpoint: model.endpoint,
      prompt,
      image_url: startImage,
      end_image_url: endImage,  // Optional - some models support this
    });

    const result = await client.pollResult(requestId, 900);
    setResults(prev => [result, ...prev]);
  };

  return (
    <div>
      <div className="upload-grid">
        <div>
          <label>Start Frame</label>
          <UploadPicker onSelect={setStartImage} />
          {startImage && <img src={startImage} className="thumb" />}
        </div>
        
        <div>
          <label>End Frame (optional)</label>
          <UploadPicker onSelect={setEndImage} />
          {endImage && <img src={endImage} className="thumb" />}
        </div>
      </div>

      <PromptInput value={prompt} onChange={setPrompt} />
      <button onClick={handleGenerate}>Generate Video</button>
    </div>
  );
}
```

---

## Chapter 16: Video-to-Video

### Learning Objectives
- Upload existing videos
- Apply effects and transformations
- Remove watermarks

```javascript
function VideoToVideoStudio({ apiKey }) {
  const [sourceVideo, setSourceVideo] = useState(null);
  const [effect, setEffect] = useState("watermark-removal");

  const effects = [
    { id: "watermark-removal", name: "Watermark Removal" },
    { id: "motion-brush", name: "Motion Brush" },
    { id: "face-swap", name: "Face Swap" },
  ];

  const handleGenerate = async () => {
    const client = new MuapiClient(apiKey);

    const { requestId } = await client.processV2V({
      endpoint: model.endpoint,
      video_url: sourceVideo,
      effect_name: effect,
    });

    const result = await client.pollResult(requestId, 900);
    setResults(prev => [result, ...prev]);
  };

  return (
    <div>
      <div className="upload-section">
        <label>Source Video</label>
        <UploadPicker accept="video/*" onSelect={setSourceVideo} />
      </div>

      <div className="effect-picker">
        {effects.map(e => (
          <button key={e.id} onClick={() => setEffect(e.id)}
                  className={effect === e.id ? "active" : ""}>
            {e.name}
          </button>
        ))}
      </div>

      <button onClick={handleGenerate} disabled={!sourceVideo}>
        Apply Effect
      </button>
    </div>
  );
}
```

### Summary

Video-to-video mode transforms existing videos — removing watermarks, applying motion effects, or swapping faces.

### Try It

1. Add a preview of the source video
2. Implement side-by-side before/after comparison
3. Add trim controls for input video duration
# Part 6: Advanced Studios

> **Goal:** Build cinema camera controls, lip sync, audio, and marketing studios.

---

## Chapter 17: Cinema Studio with Camera Controls

### Learning Objectives
- Build a camera configuration UI
- Generate cinematic prompts
- Apply camera metadata to generation

### Camera Builder

```javascript
function CinemaStudio({ apiKey }) {
  const [scene, setScene] = useState("");
  const [camera, setCamera] = useState({
    body: "ARRI Alexa 35",
    lens: "Panavision 50mm T1.9",
    focal: "50mm",
    aperture: "T2.8",
  });

  const cameras = {
    bodies: ["ARRI Alexa 35", "RED V-RAPTOR", "SONY VENICE 2"],
    lenses: ["Panavision 50mm T1.9", "Zeiss Supreme 35mm", "Cooke S4 85mm"],
    focals: ["35mm", "50mm", "85mm", "135mm"],
    apertures: ["T1.4", "T2.0", "T2.8", "T4.0", "T5.6", "T8.0", "T11"],
  };

  const buildCinematicPrompt = () => {
    return `${scene}, shot on ${camera.body} with ${camera.lens} at ${camera.focal}, aperture ${camera.aperture}, cinematic lighting, film grain, anamorphic look, volumetric lighting, professional color grading, 8K, ultra-detailed, photorealistic`;
  };

  const handleGenerate = async () => {
    const prompt = buildCinematicPrompt();
    
    const client = new MuapiClient(apiKey);
    const { requestId } = await client.generateImage({
      endpoint: "nano-banana-pro",
      prompt,
      aspect_ratio: "16:9",
    });

    const result = await client.pollResult(requestId);
    setResults(prev => [{ url: result.output, prompt, settings: camera }, ...prev]);
  };

  return (
    <div className="cinema-studio">
      <div className="camera-builder">
        {Object.entries(cameras).map(([category, options]) => (
          <div key={category} className="camera-picker">
            <h4>{category}</h4>
            <div className="scrollable-picker">
              {options.map(opt => (
                <button key={opt}
                        onClick={() => setCamera(c => ({ ...c, [category === "bodies" ? "body" : category === "lenses" ? "lens" : category === "focals" ? "focal" : "aperture"]: opt }))}
                        className={camera[category === "bodies" ? "body" : category === "lenses" ? "lens" : category === "focals" ? "focal" : "aperture"] === opt ? "active" : ""}>
                  {opt}
                </button>
              ))}
            </div>
          </div>
        ))}
      </div>

      <div className="cinema-preview">
        <div className="camera-summary">
          <h3>{camera.body}</h3>
          <p>{camera.lens} | {camera.focal} | {camera.aperture}</p>
        </div>

        <textarea value={scene} onChange={e => setScene(e.target.value)}
                  placeholder="Describe your cinematic shot..." />

        <div className="prompt-preview">
          <strong>Generated Prompt:</strong>
          <p className="text-sm text-gray-500">{buildCinematicPrompt()}</p>
        </div>

        <button onClick={handleGenerate}>Shoot</button>
      </div>

      {results.length > 0 && (
        <div className="canvas">
          <img src={results[0].url} />
        </div>
      )}
    </div>
  );
}
```

### Summary

The Cinema Studio lets users configure camera bodies, lenses, focal lengths, and apertures — generating rich cinematic prompts that produce film-like images.

### Try It

1. Add visual preview images for each camera option
2. Implement a "random" button that picks random gear
3. Add camera preset templates (e.g., "Horror", "Romantic", "Action")

---

## Chapter 18: Lip Sync Studio

### Learning Objectives
- Handle dual input (image + audio, video + audio)
- Process lip sync jobs
- Display talking video results

### Lip Sync Studio

```javascript
function LipSyncStudio({ apiKey }) {
  const [mode, setMode] = useState("image"); // image or video
  const [sourceUrl, setSourceUrl] = useState(null);
  const [audioUrl, setAudioUrl] = useState(null);
  const [model, setModel] = useState(lipsyncModels[0]);

  const handleGenerate = async () => {
    const client = new MuapiClient(apiKey);

    const params = {
      endpoint: model.endpoint,
      [mode === "image" ? "image_url" : "video_url"]: sourceUrl,
      audio_url: audioUrl,
    };

    const { requestId } = await client.processLipSync(params);
    const result = await client.pollResult(requestId, 300, 2000);
    
    setResults(prev => [result, ...prev]);
  };

  return (
    <div className="lipsync-studio">
      <div className="mode-toggle">
        <button onClick={() => setMode("image")}
                className={mode === "image" ? "active" : ""}>
          Photo + Audio
        </button>
        <button onClick={() => setMode("video")}
                className={mode === "video" ? "active" : ""}>
          Video + Audio
        </button>
      </div>

      <div className="input-section">
        <div className="input-group">
          <label>{mode === "image" ? "Portrait Photo" : "Source Video"}</label>
          <UploadPicker accept={mode === "image" ? "image/*" : "video/*"}
                        onSelect={setSourceUrl} />
          {sourceUrl && mode === "image" && <img src={sourceUrl} className="preview" />}
          {sourceUrl && mode === "video" && <video src={sourceUrl} className="preview" controls />}
        </div>

        <div className="input-group">
          <label>Audio File (speech/music)</label>
          <UploadPicker accept="audio/*" onSelect={setAudioUrl} />
          {audioUrl && <audio src={audioUrl} controls />}
        </div>
      </div>

      <button onClick={handleGenerate}
              disabled={!sourceUrl || !audioUrl}>
        Generate Lip Sync
      </button>

      <div className="results">
        {results.map((r, i) => (
          <video key={i} src={r.output} controls className="result-video" />
        ))}
      </div>
    </div>
  );
}
```

### Summary

Lip Sync combines a portrait photo or video with audio to produce a talking-head video. Two modes support different input types.

### Try It

1. Add downloadable output
2. Implement batch audio processing
3. Add voice cloning integration

---

## Chapter 19: Audio and Marketing Studios

### Learning Objectives
- Build audio generation (TTS, music)
- Build marketing studio for brand assets

### Audio Studio (Concept)

```javascript
function AudioStudio({ apiKey }) {
  const modes = [
    { id: "tts", name: "Text to Speech" },
    { id: "music", name: "Music Generation" },
    { id: "sfx", name: "Sound Effects" },
  ];

  const [mode, setMode] = useState("tts");
  const [text, setText] = useState("");
  const [voice, setVoice] = useState("alloy");

  const handleGenerate = async () => {
    const client = new MuapiClient(apiKey);
    const { requestId } = await client.callEndpoint("tts-1", { text, voice });
    const result = await client.pollResult(requestId, 120);
    setAudios(prev => [result.output, ...prev]);
  };

  return (
    <div>
      <div className="mode-selector">
        {modes.map(m => (
          <button key={m.id} onClick={() => setMode(m.id)}
                  className={mode === m.id ? "active" : ""}>{m.name}</button>
        ))}
      </div>

      {mode === "tts" && (
        <div>
          <textarea value={text} onChange={e => setText(e.target.value)}
                    placeholder="Enter text to speak..." />
          <select value={voice} onChange={e => setVoice(e.target.value)}>
            <option value="alloy">Alloy</option>
            <option value="echo">Echo</option>
            <option value="fable">Fable</option>
          </select>
          <button onClick={handleGenerate}>Generate Speech</button>
        </div>
      )}
    </div>
  );
}
```

### Marketing Studio (Concept)

The Marketing Studio generates brand assets — social media images, ad creatives, product photos — using templates and brand guidelines.

```javascript
function MarketingStudio({ apiKey }) {
  const [brandName, setBrandName] = useState("");
  const [productUrl, setProductUrl] = useState("");
  const [style, setStyle] = useState("modern");

  const handleGenerateAd = async () => {
    const client = new MuapiClient(apiKey);
    const prompt = `Product advertisement for ${brandName}, ${style} style, professional product photography, studio lighting, clean background, commercial grade`;
    const { requestId } = await client.generateImage({
      endpoint: "midjourney-6",
      prompt,
    });
    const result = await client.pollResult(requestId);
    setResults(prev => [result.output, ...prev]);
  };

  return (
    <div>
      <input value={brandName} onChange={e => setBrandName(e.target.value)}
             placeholder="Brand name" />
      <input value={productUrl} onChange={e => setProductUrl(e.target.value)}
             placeholder="Product URL" />
      <button onClick={handleGenerateAd}>Generate Ad Creative</button>
    </div>
  );
}
```

### Summary

The Audio and Marketing studios extend the platform with TTS, music generation, and branded content creation.

### Try It

1. Add waveform visualization for audio results
2. Implement brand kit storage (colors, logos, fonts)
3. Add batch generation for ad variants
# Part 7: AI Agents and Workflows

> **Goal:** Build the AI agent chat system and workflow builder.

---

## Chapter 20: Agent Architecture

### Learning Objectives
- Design agent data model
- Build create/edit interface
- Store agent configurations

### Agent Data Model

```javascript
const agentSchema = {
  id: "unique-id",
  name: "Creative Director",
  description: "Helps generate video concepts",
  systemPrompt: "You are a creative director...",
  model: "gpt-4o",
  temperature: 0.7,
  createdAt: "2026-01-01T00:00:00Z",
  updatedAt: "2026-01-01T00:00:00Z",
};
```

### Create Agent Page

```javascript
// app/agents/create/page.js
"use client";

import { useState } from "react";

export default function CreateAgentPage() {
  const [agent, setAgent] = useState({
    name: "",
    description: "",
    systemPrompt: "",
    model: "gpt-4o",
    temperature: 0.7,
  });

  const handleSave = async () => {
    const response = await fetch("/api/v1/creative-agent", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ config: agent }),
    });
    const result = await response.json();
    router.push(`/agents/${result.id}`);
  };

  return (
    <div className="agent-editor">
      <input value={agent.name} onChange={e => setAgent(a => ({ ...a, name: e.target.value }))}
             placeholder="Agent name" />
      <textarea value={agent.description} onChange={e => setAgent(a => ({ ...a, description: e.target.value }))}
                placeholder="Description" />
      <textarea value={agent.systemPrompt} onChange={e => setAgent(a => ({ ...a, systemPrompt: e.target.value }))}
                placeholder="System prompt..." className="prompt-editor" />
      <button onClick={handleSave}>Create Agent</button>
    </div>
  );
}
```

### Summary

Agents are configurable AI assistants with custom system prompts. Each agent can be assigned to different creative tasks.

### Try It

1. Add agent templates (e.g., "Video Script Writer", "Image Prompt Engineer")
2. Implement agent sharing via URL
3. Add agent version history

---

## Chapter 21: Conversation System

### Learning Objectives
- Build chat interface
- Manage conversation history
- Stream responses

### Chat Interface

```javascript
// app/agents/[agent_id]/page.js
"use client";

import { useState, useRef } from "react";

export default function AgentChatPage({ params }) {
  const [messages, setMessages] = useState([]);
  const [input, setInput] = useState("");
  const messagesEndRef = useRef(null);

  const handleSend = async () => {
    const userMsg = { role: "user", content: input };
    setMessages(prev => [...prev, userMsg]);
    setInput("");

    const response = await fetch("/api/v1/creative-agent/chat", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        agent_id: params.agent_id,
        messages: [...messages, userMsg],
      }),
    });

    const reader = response.body.getReader();
    const decoder = new TextDecoder();
    let assistantMsg = { role: "assistant", content: "" };

    while (true) {
      const { done, value } = await reader.read();
      if (done) break;

      const chunk = decoder.decode(value);
      assistantMsg.content += chunk;

      setMessages(prev => {
        const updated = [...prev];
        if (updated[updated.length - 1]?.role === "assistant") {
          updated[updated.length - 1] = { ...assistantMsg };
        } else {
          updated.push({ ...assistantMsg });
        }
        return updated;
      });
    }
  };

  return (
    <div className="chat-container">
      <div className="messages">
        {messages.map((msg, i) => (
          <div key={i} className={`message message-${msg.role}`}>
            {msg.content}
          </div>
        ))}
        <div ref={messagesEndRef} />
      </div>

      <div className="chat-input">
        <input value={input} onChange={e => setInput(e.target.value)}
               onKeyDown={e => e.key === "Enter" && handleSend()}
               placeholder="Type a message..." />
        <button onClick={handleSend}>Send</button>
      </div>
    </div>
  );
}
```

### Summary

The conversation system provides a ChatGPT-like interface for agents with streaming responses and full message history.

### Try It

1. Add markdown rendering for agent responses
2. Implement conversation branching
3. Add token usage counter

---

## Chapter 22: Workflow Builder

### Learning Objectives
- Design visual workflow builder
- Chain generation steps
- Execute multi-stage pipelines

### Workflow Concept

```javascript
const workflowExample = {
  id: "wf-123",
  name: "Product Photography Pipeline",
  steps: [
    {
      type: "generate-image",
      model: "midjourney-6",
      prompt: "{input.product} on white background, studio lighting",
      output: "product_shot",
    },
    {
      type: "remove-background",
      input: "{steps.product_shot}",
      output: "product_cutout",
    },
    {
      type: "generate-video",
      model: "kling-1.6",
      prompt: "{input.product} rotating slowly, 360 view",
      output: "product_video",
    },
  ],
};
```

### Workflow Executor

```javascript
async function executeWorkflow(workflow, inputs, apiKey) {
  const results = {};
  const client = new MuapiClient(apiKey);

  for (const step of workflow.steps) {
    const resolvedPrompt = resolveTemplate(step.prompt, { input: inputs, steps: results });

    let output;
    if (step.type === "generate-image") {
      const { requestId } = await client.generateImage({
        endpoint: step.model,
        prompt: resolvedPrompt,
      });
      output = await client.pollResult(requestId);
    } else if (step.type === "generate-video") {
      const { requestId } = await client.generateVideo({
        endpoint: step.model,
        prompt: resolvedPrompt,
      });
      output = await client.pollResult(requestId, 900);
    } else if (step.type === "remove-background") {
      const { requestId } = await client.processV2V({
        endpoint: "remove-background",
        image_url: results[step.input],
      });
      output = await client.pollResult(requestId);
    }

    results[step.output] = output.output;
    // Emit progress event
    onStepComplete?.(step, output);
  }

  return results;
}
```

### Summary

The workflow builder chains multiple generation steps into pipelines. Each step can reference inputs or outputs from previous steps.

### Try It

1. Add conditional branching (if/else based on output analysis)
2. Implement workflow templates library
3. Add parallel step execution
# Part 8: Desktop and Distribution

> **Goal:** Package the studio as a desktop app with Electron and support local model inference.

---

## Chapter 23: Electron Desktop Shell

### Learning Objectives
- Set up Electron main process
- Load the Vite app in Electron
- Handle system tray and window management

### Electron Main Process

```javascript
// electron/main.js
import { app, BrowserWindow } from "electron";
import path from "path";

let mainWindow;

app.whenReady().then(() => {
  mainWindow = new BrowserWindow({
    width: 1400,
    height: 900,
    minWidth: 1024,
    minHeight: 700,
    webPreferences: {
      preload: path.join(__dirname, "preload.js"),
      nodeIntegration: false,
      contextIsolation: true,
    },
  });

  // In dev, load Vite dev server
  if (process.env.NODE_ENV === "development") {
    mainWindow.loadURL("http://localhost:5173");
    mainWindow.webContents.openDevTools();
  } else {
    // In production, load built files
    mainWindow.loadFile(path.join(__dirname, "../dist/index.html"));
  }
});

app.on("window-all-closed", () => {
  if (process.platform !== "darwin") app.quit();
});
```

### Preload Script

```javascript
// electron/preload.js
import { contextBridge, ipcRenderer } from "electron";

contextBridge.exposeInMainWorld("electronAPI", {
  // Local inference
  runLocalModel: (modelId, params) =>
    ipcRenderer.invoke("run-local-model", modelId, params),
  
  // File system
  selectDirectory: () =>
    ipcRenderer.invoke("select-directory"),
  
  // App info
  getAppVersion: () =>
    ipcRenderer.invoke("get-app-version"),
});
```

### Package Configuration

```json
// package.json (electron-related scripts)
{
  "scripts": {
    "electron:dev": "concurrently \"vite\" \"wait-on http://localhost:5173 && electron .\"",
    "electron:build": "vite build && electron-builder",
    "electron:build:mac": "vite build && electron-builder --mac",
    "electron:build:win": "vite build && electron-builder --win",
    "electron:build:linux": "vite build && electron-builder --linux"
  },
  "build": {
    "appId": "com.open-generative-ai.app",
    "productName": "Open Generative AI",
    "directories": {
      "output": "release"
    },
    "files": [
      "dist/**/*",
      "electron/**/*",
      "package.json"
    ],
    "mac": {
      "target": "dmg"
    },
    "win": {
      "target": "nsis"
    },
    "linux": {
      "target": "AppImage"
    }
  }
}
```

### Summary

Electron wraps the Vite-built app in a native desktop window. The preload script exposes local inference APIs securely.

### Try It

1. Add a system tray icon
2. Implement auto-updater
3. Add GPU acceleration detection

---

## Chapter 24: Local Model Inference

### Learning Objectives
- Run models locally via Electron IPC
- Manage model downloads
- Support remote GPU servers

### Local Inference Provider

```javascript
// electron/lib/localInference.js
import { spawn } from "child_process";
import path from "path";

class LocalInferenceProvider {
  constructor() {
    this.binaries = {
      "z-image-turbo": path.join(process.resourcesPath, "bin", "z-image"),
      "dreamshaper": path.join(process.resourcesPath, "bin", "sd.cpp"),
    };
  }

  async generate(modelId, params) {
    const binary = this.binaries[modelId];
    if (!binary) throw new Error(`Unknown local model: ${modelId}`);

    const args = [
      "--prompt", params.prompt,
      "--steps", params.steps || 8,
      "--output", path.join(app.getPath("temp"), `output-${Date.now()}.png`),
    ];

    return new Promise((resolve, reject) => {
      const process = spawn(binary, args);

      process.stdout.on("data", (data) => {
        // Parse progress from output
        this._emitProgress(data.toString());
      });

      process.on("close", (code) => {
        if (code === 0) {
          resolve({ output: args[args.length - 1] });
        } else {
          reject(new Error(`Process exited with code ${code}`));
        }
      });

      process.on("error", reject);
    });
  }
}
```

### IPC Handlers

```javascript
// electron/main.js
import { ipcMain } from "electron";
import { LocalInferenceProvider } from "./lib/localInference.js";

const localAI = new LocalInferenceProvider();

ipcMain.handle("run-local-model", async (event, modelId, params) => {
  try {
    const result = await localAI.generate(modelId, params);
    return { success: true, ...result };
  } catch (error) {
    return { success: false, error: error.message };
  }
});
```

### Remote GPU Server (Wan2GP)

```javascript
// electron/lib/wan2gpProvider.js
class Wan2GPProvider {
  constructor(serverUrl = "http://localhost:7860") {
    this.serverUrl = serverUrl;
  }

  async generate(modelId, params) {
    const response = await fetch(`${this.serverUrl}/api/predict`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        model: modelId,
        prompt: params.prompt,
        image: params.image,
      }),
    });

    return response.json();
  }
}
```

### Summary

Local inference uses bundled binaries (sd.cpp) or connects to a remote Gradio server (Wan2GP). The Electron IPC bridge keeps the UI responsive.

### Try It

1. Add model download progress bar
2. Implement model cache management
3. Add GPU/CPU fallback detection

---

## Chapter 25: Vite Standalone Build

### Learning Objectives
- Configure Vite for production
- Build the standalone SPA
- Proxy API requests in development

### Vite Configuration

```javascript
// vite.config.mjs
import { defineConfig } from "vite";

export default defineConfig({
  root: ".",
  build: {
    outDir: "dist",
    emptyOutDir: true,
  },
  server: {
    port: 5173,
    proxy: {
      "/api": {
        target: "https://api.muapi.ai",
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ""),
      },
    },
  },
});
```

### Production Build

```bash
# Build the standalone app
npm run vite:build

# Output: dist/
# ├── index.html
# ├── assets/
# │   ├── index-abc123.js
# │   └── index-abc123.css
# └── public/

# Preview the build
npx vite preview

# Build for Electron
npm run electron:build
```

### Summary

Vite builds a lightweight standalone version of the studio. The dev server proxies API calls to Muapi.ai. The production build is consumed by both the browser and Electron.

### Try It

1. Add code splitting for studio components
2. Implement service worker for offline support
3. Add bundle analysis with `vite-bundle-visualizer`
# Part 9: Testing and Deployment

> **Goal:** Test the studio components and deploy to production.

---

## Chapter 26: Testing with Jest

### Learning Objectives
- Write unit tests for the Muapi client
- Test React components
- Mock API calls

### Test Setup

```javascript
// jest.config.js
module.exports = {
  testEnvironment: "jsdom",
  setupFilesAfterSetup: ["<rootDir>/tests/setup.js"],
  moduleNameMapper: {
    "\\.css$": "identity-obj-proxy",
  },
};
```

### Testing the API Client

```javascript
// tests/muapi.test.js
import { MuapiClient } from "../src/lib/muapi";

describe("MuapiClient", () => {
  let client;

  beforeEach(() => {
    client = new MuapiClient("test-key");
    global.fetch = jest.fn();
  });

  test("generateImage submits correct payload", async () => {
    fetch.mockResolvedValueOnce({
      ok: true,
      json: async () => ({ id: "req-123" }),
    });

    const result = await client.generateImage({
      endpoint: "flux-schnell",
      prompt: "a cat",
      aspectRatio: "1:1",
    });

    expect(fetch).toHaveBeenCalledWith(
      "https://api.muapi.ai/api/v1/flux-schnell",
      expect.objectContaining({
        method: "POST",
        headers: expect.objectContaining({
          "x-api-key": "test-key",
        }),
        body: expect.stringContaining("a cat"),
      })
    );
    expect(result.requestId).toBe("req-123");
  });

  test("throws on 401", async () => {
    fetch.mockResolvedValueOnce({ status: 401 });

    await expect(
      client.generateImage({ endpoint: "test", prompt: "test" })
    ).rejects.toThrow("Invalid API key");
  });
});
```

### Testing the Poll Pattern

```javascript
describe("pollResult", () => {
  test("polls until success", async () => {
    fetch
      .mockResolvedValueOnce({ status: 202, json: async () => ({}) })
      .mockResolvedValueOnce({ status: 202, json: async () => ({}) })
      .mockResolvedValueOnce({
        status: 200,
        json: async () => ({ output: "https://example.com/img.png" }),
      });

    const result = await client.pollResult("req-123", 5, 10);
    expect(result.output).toBe("https://example.com/img.png");
    expect(fetch).toHaveBeenCalledTimes(3);
  });

  test("times out after max attempts", async () => {
    fetch.mockResolvedValue({ status: 202, json: async () => ({}) });

    await expect(
      client.pollResult("req-123", 3, 10)
    ).rejects.toThrow("timed out");
  });
});
```

### Summary

Jest tests cover the API client, polling logic, and React components. Mocking fetch avoids actual API calls during tests.

### Try It

1. Add tests for the model catalog filtering
2. Test the prompt enhancer utility
3. Test the upload proxy route handlers

---

## Chapter 27: Docker Deployment

### Learning Objectives
- Containerize the Next.js app
- Set up Docker Compose
- Deploy with environment variables

### Dockerfile

```dockerfile
# Dockerfile
FROM node:20-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV PORT=3000

COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
COPY --from=builder /app/package*.json ./
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/next.config.mjs ./
COPY --from=builder /app/middleware.js ./

EXPOSE 3000
CMD ["npm", "start"]
```

### Docker Compose

```yaml
# docker-compose.yml
version: "3.8"

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
    restart: unless-stopped
```

### Deployment

```bash
# Build and run
docker compose up -d

# Or build manually
docker build -t open-generative-ai .
docker run -p 3000:3000 open-generative-ai
```

### Summary

Docker provides a consistent deployment environment. The production build includes only what's needed to run.

### Try It

1. Add health check endpoint
2. Implement Docker multi-stage build optimization
3. Add nginx reverse proxy config

---

## Chapter 28: CI/CD Pipeline

### Learning Objectives
- Set up GitHub Actions
- Run tests on push
- Build and release on tag

### GitHub Actions

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: "npm"
      
      - run: npm ci
      - run: npm test
      - run: npm run lint

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: build
          path: .next/

  release:
    if: startsWith(github.ref, 'refs/tags/v')
    needs: build
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run electron:build
      - uses: actions/upload-artifact@v4
        with:
          name: release-${{ matrix.os }}
          path: release/
```

### Summary

CI/CD automates testing, building, and releasing. Tests run on every PR, and tagged releases trigger desktop builds for all platforms.

### Try It

1. Add code coverage reporting
2. Implement automated Docker image publishing
3. Add end-to-end tests with Playwright
# Back Matter

---

## Appendix A: Full Dependency List

### Production Dependencies

```
next@15.x
react@19.x
react-dom@19.x
tailwindcss@3.x
autoprefixer@10.x
postcss@8.x
@fontsource/inter
```

### Development Dependencies

```
vite@5.x
electron@33.x
electron-builder
jest@29.x
@testing-library/react
@testing-library/jest-dom
eslint
prettier
concurrently
wait-on
```

### Optional / Workspace

```
@muapi/studio (workspace:*)
vibe-workflow (workspace:*)
open-poe-ai (workspace:*)
open-ai-design-agent (workspace:*)
```

---

## Appendix B: API Reference

### Muapi.ai API

```
Base URL: https://api.muapi.ai

Headers:
  x-api-key: <your-api-key>
  Content-Type: application/json
```

#### Image Generation

```
POST /api/v1/{endpoint}
Body: { prompt, aspect_ratio, negative_prompt, guidance_scale, num_outputs }

POST /api/v1/predictions/{requestId}/result
Response: { output: "url", status: "completed" }
```

#### Video Generation

```
POST /api/v1/{endpoint}
Body: { prompt, duration, resolution }

GET /api/v1/predictions/{requestId}/result
Response: { output: "url", status: "completed" }
```

#### Image-to-Video

```
POST /api/v1/{endpoint}
Body: { prompt, image_url, end_image_url }
```

#### Lip Sync

```
POST /api/v1/{endpoint}
Body: { image_url or video_url, audio_url }
```

#### File Upload

```
GET /api/v1/get_upload_url
Response: { url: "presigned-s3-url" }

PUT {url}
Body: binary file data
```

### Error Codes

| Code | Description |
|------|-------------|
| 401 | Invalid API key |
| 429 | Rate limit exceeded |
| 500 | Internal server error |

---

## Appendix C: Model Catalog

### Text-to-Image Models

| Model ID | Name | Provider |
|----------|------|----------|
| flux-schnell | Flux Schnell | API |
| flux-dev | Flux Dev | API |
| midjourney-6 | Midjourney 6 | API |
| ideogram-v2 | Ideogram v2 | API |
| sdxl | SDXL | API/Local |
| recraft-v3 | Recraft v3 | API |
| playground-v3 | Playground v3 | API |
| nano-banana-pro | Nano Banana Pro | API |

### Text-to-Video Models

| Model ID | Name | Max Duration |
|----------|------|-------------|
| kling-1.6 | Kling 1.6 | 10s |
| veo-2 | Veo 2 | 30s |
| sora | Sora | 20s |
| seedance-2.0 | Seedance 2.0 | 10s |
| luma-ray | Luma Ray | 10s |
| pika-2 | Pika 2 | 10s |
| runway-gen3 | Runway Gen 3 | 10s |

### Lip Sync Models

| Model ID | Type |
|----------|------|
| infinite-talk | Image + Audio |
| ltx-lipsync | Video + Audio |
| wav2lip | Image + Audio |

### Local Models (Electron)

| Model ID | Engine |
|----------|--------|
| z-image-turbo | sd.cpp (8-step) |
| z-image-base | sd.cpp |
| dreamshaper-8 | sd.cpp |
| realistic-vision | sd.cpp |
| sdxl | sd.cpp |

---

## Glossary

| Term | Definition |
|------|------------|
| Agent | Configurable AI assistant with custom system prompt |
| API Key | Authentication token for Muapi.ai service |
| Aspect Ratio | Width-to-height ratio of generated media (e.g., 16:9) |
| Canvas | Full-screen overlay for viewing generation results |
| Cinema Studio | Studio with virtual camera controls for cinematic shots |
| Electron | Framework for building desktop apps with web technologies |
| Endpoint | Muapi.ai API path corresponding to a specific model |
| Generation | A single AI model inference producing an image/video/audio |
| Guidance Scale | Parameter controlling how closely the output follows the prompt |
| I2I | Image-to-Image — generate from reference image |
| I2V | Image-to-Video — generate video from reference image |
| Lip Sync | Talking video generated from portrait photo + audio |
| LoRA | Low-rank adaptation — fine-tuned model add-on |
| Model Catalog | Registry of all available AI models with their parameters |
| Monorepo | Single repository containing multiple packages |
| Muapi.ai | API gateway providing access to 200+ AI models |
| Negative Prompt | Description of what to avoid in the generation |
| Polling | Repeated API calls to check generation completion |
| Presigned URL | Temporary S3 URL for secure file upload |
| Seed | Fixed random number for reproducible generations |
| Submodule | Git repository linked as a subdirectory of another repo |
| T2I | Text-to-Image — generate from text prompt |
| T2V | Text-to-Video — generate video from text prompt |
| V2V | Video-to-Video — transform existing video |
| Vite | Modern build tool for frontend projects |
| Wan2GP | Remote GPU server for running local models |
| Workspace | npm package within a monorepo |

---

## Index

- Agent architecture, Ch 20
- API key management, Ch 3, Ch 7
- API proxy middleware, Ch 6
- App Router (Next.js), Ch 2
- Audio generation, Ch 19
- Camera controls, Ch 17
- Catch-all routes, Ch 2
- Chat interface, Ch 21
- CI/CD pipeline, Ch 28
- Cinema studio, Ch 17
- Client components, Ch 2
- Component composition, Ch 3
- Conversation system, Ch 21
- Docker deployment, Ch 27
- Dynamic parameters UI, Ch 8
- Electron desktop, Ch 23
- File uploads, Ch 10
- GitHub Actions, Ch 28
- Image generation, Ch 11
- Image-to-image, Ch 12
- Image-to-video, Ch 15
- Jest testing, Ch 26
- Job persistence, Ch 9
- Layouts (Next.js), Ch 5
- Lip sync, Ch 18
- Local inference, Ch 24
- LocalStorage history, Ch 9-10
- Marketing studio, Ch 19
- Middleware (Next.js), Ch 6
- Model catalog, Ch 8
- Monorepo setup, Ch 4
- Muapi client, Ch 7
- npm workspaces, Ch 4
- Parameters controls, Ch 13
- Pending jobs, Ch 9
- Poll-based generation, Ch 9
- Prompt enhancer, Ch 13
- React hooks, Ch 3
- Route handlers, Ch 6
- S3 upload proxy, Ch 10
- Server components, Ch 2
- Streaming responses, Ch 21
- Text-to-image, Ch 11
- Text-to-video, Ch 14
- Upload history, Ch 10
- Video generation, Ch 14-16
- Video-to-video, Ch 16
- Vite configuration, Ch 25
- Wan2GP remote server, Ch 24
- Workflow builder, Ch 22
- Workspace packages, Ch 4

---

*End of Book*
