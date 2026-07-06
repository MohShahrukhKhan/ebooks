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
