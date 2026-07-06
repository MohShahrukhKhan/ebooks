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
