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
