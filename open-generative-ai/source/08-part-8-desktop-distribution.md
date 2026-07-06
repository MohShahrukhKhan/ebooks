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
