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
