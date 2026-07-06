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
