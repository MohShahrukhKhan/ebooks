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
