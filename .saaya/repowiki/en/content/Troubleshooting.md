```markdown
<cite>
**Referenced Files in This Document**
- [package.json](file://package.json)
- [README.md](file://README.md)
</cite>

---

# **Sayaclaw AI Orchestrator: Comprehensive Troubleshooting Guide**

## **Table of Contents**
1. [Installation Errors](#1-installation-errors)
   - [1.1 Dependency Conflicts](#11-dependency-conflicts)
   - [1.2 Node.js/Bun Version Issues](#12-nodejsbun-version-issues)
   - [1.3 Permission Errors](#13-permission-errors)
2. [Runtime Errors](#2-runtime-errors)
   - [2.1 Module Not Found](#21-module-not-found)
   - [2.2 Type Errors](#22-type-errors)
   - [2.3 AI SDK Initialization Failures](#23-ai-sdk-initialization-failures)
3. [Performance Bottlenecks](#3-performance-bottlenecks)
   - [3.1 Memory Leaks](#31-memory-leaks)
   - [3.2 Slow API Responses](#32-slow-api-responses)
   - [3.3 High CPU Usage](#33-high-cpu-usage)
4. [AI Model-Specific Issues](#4-ai-model-specific-issues)
   - [4.1 Timeouts](#41-timeouts)
   - [4.2 Rate Limits](#42-rate-limits)
   - [4.3 Invalid API Keys](#43-invalid-api-keys)
5. [Logging and Debugging Tips](#5-logging-and-debugging-tips)
   - [5.1 Enabling Verbose Logging](#51-enabling-verbose-logging)
   - [5.2 Debugging CLI Arguments](#52-debugging-cli-arguments)
   - [5.3 Inspecting Network Requests](#53-inspecting-network-requests)
6. [Frequently Asked Questions (FAQ)](#6-frequently-asked-questions-faq)
7. [Error Flow Diagram](#7-error-flow-diagram)

---

## **1. Installation Errors**

### **1.1 Dependency Conflicts**
**Symptoms:**
- `bun install` fails with `ERESOLVE` or version mismatch errors.
- Conflicts between `@ai-sdk/google`, `ai`, or `telegraf` versions.

**Example Error:**
```bash
error: Could not resolve "@ai-sdk/google@^3.0.80" with "ai@^6.0.196"
```

**Solutions:**
1. **Lock Versions Explicitly**
   Pin dependencies in `package.json`:
   ```json
   "dependencies": {
     "@ai-sdk/google": "3.0.80",
     "ai": "6.0.196"
   }
   ```
2. **Clean Reinstall**
   ```bash
   rm -rf node_modules bun.lockb
   bun install --force
   ```
3. **Check Peer Dependencies**
   Ensure `typescript@^5` is installed (required by `peerDependencies`).

**Section sources:**
- [package.json](file://package.json)

---

### **1.2 Node.js/Bun Version Issues**
**Symptoms:**
- `Error: Requires Bun >= 1.0.0` or `SyntaxError: Cannot use 'import' outside a module`.
- Project uses `"type": "module"` (ESM), but Node.js < 14 is used.

**Solutions:**
1. **Upgrade Bun**
   ```bash
   bun upgrade
   ```
2. **Verify Bun Version**
   ```bash
   bun --version  # Must be >= 1.0.0
   ```
3. **Fallback: Use Node.js with `--experimental-modules`**
   ```bash
   node --experimental-modules index.ts
   ```

**Section sources:**
- [package.json](file://package.json) (`"type": "module"`)
- [README.md](file://README.md) (Bun requirement)

---

### **1.3 Permission Errors**
**Symptoms:**
- `EPERM` or `EACCES` when installing global binaries.
- `sayaclaw` command not found after installation.

**Solutions:**
1. **Reinstall with `--global`**
   ```bash
   bun install --global
   ```
2. **Check `PATH`**
   Ensure Bun’s binary directory is in `PATH`:
   ```bash
   echo $PATH | grep bun
   ```
3. **Manual Linking**
   ```bash
   ln -s $(bun which sayaclaw) /usr/local/bin/sayaclaw
   ```

**Section sources:**
- [package.json](file://package.json) (`"bin"` field)

---

## **2. Runtime Errors**

### **2.1 Module Not Found**
**Symptoms:**
- `Error: Cannot find module '@clack/prompts'`
- `Error [ERR_MODULE_NOT_FOUND]: Cannot find package 'telegraf'`

**Example Stack Trace:**
```bash
Error: Cannot find module '@clack/prompts'
    at <anonymous> (index.ts:3:20)
```

**Solutions:**
1. **Reinstall Dependencies**
   ```bash
   bun install --production
   ```
2. **Check `node_modules` Integrity**
   ```bash
   ls node_modules/@clack
   ```
3. **Verify `package.json` Spelling**
   Ensure no typos in dependency names.

**Section sources:**
- [package.json](file://package.json)

---

### **2.2 Type Errors**
**Symptoms:**
- `TypeError: Cannot read property 'generateText' of undefined` (AI SDK).
- `TypeError: options.prompt is not a function` (Firecrawl).

**Example:**
```typescript
const result = await ai.generateText({ prompt: "Hello" }); // Fails
```

**Solutions:**
1. **Check AI Provider Initialization**
   Ensure the AI client is properly configured:
   ```typescript
   import { createAI } from "ai";
   const ai = createAI({ provider: "openrouter" }); // Missing?
   ```
2. **Validate Input Types**
   Use TypeScript interfaces for prompts:
   ```typescript
   interface PromptOptions {
     prompt: string;
     model?: string;
   }
   ```

**Section sources:**
- [package.json](file://package.json) (`@ai-sdk/google`, `ai`)

---

### **2.3 AI SDK Initialization Failures**
**Symptoms:**
- `Error: No API key provided for OpenRouter`.
- `FirecrawlError: Invalid API key`.

**Solutions:**
1. **Set Environment Variables**
   ```bash
   export OPENROUTER_API_KEY="your_key"
   export FIRECRAWL_API_KEY="your_key"
   ```
2. **Verify `.env` File**
   Ensure keys are loaded:
   ```env
   OPENROUTER_API_KEY=sk-...
   FIRECRAWL_API_KEY=fc-...
   ```

**Section sources:**
- [README.md](file://README.md) (Usage context)

---

## **3. Performance Bottlenecks**

### **3.1 Memory Leaks**
**Symptoms:**
- Process memory grows indefinitely (check via `htop` or `process.memoryUsage()`).
- `JavaScript heap out of memory` errors.

**Debugging Steps:**
1. **Heap Snapshot**
   ```bash
   bun --inspect index.ts
   ```
   Use Chrome DevTools to capture heap snapshots.
2. **Identify Leaking Modules**
   Common culprits: `telegraf` (bot sessions), `marked` (large HTML parsing).

**Solutions:**
- **Limit Concurrent Operations**
  Use `p-limit` for AI calls:
  ```typescript
  import pLimit from "p-limit";
  const limit = pLimit(5); // Max 5 concurrent requests
  ```

**Section sources:**
- [package.json](file://package.json) (`telegraf`, `marked`)

---

### **3.2 Slow API Responses**
**Symptoms:**
- AI model responses take >30 seconds.
- Firecrawl web scraping hangs.

**Solutions:**
1. **Timeout Configuration**
   ```typescript
   const result = await ai.generateText({
     prompt: "...",
     timeout: 10000, // 10s
   });
   ```
2. **Retry with Exponential Backoff**
   ```typescript
   const retry = async (fn, retries = 3) => {
     try {
       return await fn();
     } catch (e) {
       if (retries <= 0) throw e;
       await new Promise(r => setTimeout(r, 1000 * (4 - retries)));
       return retry(fn, retries - 1);
     }
   };
   ```

**Section sources:**
- [package.json](file://package.json) (`@mendable/firecrawl-js`)

---

### **3.3 High CPU Usage**
**Symptoms:**
- CPU spikes during `marked` HTML parsing or `figlet` ASCII art generation.

**Solutions:**
1. **Offload Heavy Tasks**
   Use worker threads for CPU-intensive operations:
   ```typescript
   const worker = new Worker("worker.ts", { type: "module" });
   ```
2. **Optimize `marked` Usage**
   Disable unnecessary features:
   ```typescript
   import { marked } from "marked";
   marked.setOptions({ gfm: true, breaks: false }); // Reduce overhead
   ```

**Section sources:**
- [package.json](file://package.json) (`marked`, `figlet`)

---

## **4. AI Model-Specific Issues**

### **4.1 Timeouts**
**Symptoms:**
- `Error: Request timeout (504 Gateway Timeout)` from OpenRouter.
- Firecrawl returns `TimeoutError: Request exceeded 60s`.

**Solutions:**
1. **Increase Timeout**
   ```typescript
   const firecrawl = new Firecrawl({ apiKey: "..." });
   await firecrawl.scrapeURL("https://...", { timeout: 120000 }); // 2min
   ```
2. **Fallback Models**
   Switch to a faster model:
   ```typescript
   const ai = createAI({ provider: "google", model: "gemini-flash" });
   ```

**Section sources:**
- [package.json](file://package.json) (`@ai-sdk/google`, `@mendable/firecrawl-js`)

---

### **4.2 Rate Limits**
**Symptoms:**
- `429 Too Many Requests` from OpenRouter/AI providers.
- Firecrawl returns `RateLimitError: Quota exceeded`.

**Solutions:**
1. **Implement Rate Limiting**
   Use `p-rate-limit`:
   ```typescript
   import rateLimit from "p-rate-limit";
   const limit = rateLimit({ interval: 60 * 1000, maxCalls: 100 });
   await limit(() => ai.generateText({ prompt: "..." }));
   ```
2. **Check Quota Status**
   Monitor usage via provider dashboards (OpenRouter, Firecrawl).

**Section sources:**
- [package.json](file://package.json) (AI providers)

---

### **4.3 Invalid API Keys**
**Symptoms:**
- `401 Unauthorized` or `Invalid API key` errors.

**Solutions:**
1. **Validate Keys Programmatically**
   ```typescript
   try {
     await ai.generateText({ prompt: "test" });
   } catch (e) {
     if (e.message.includes("API key")) {
       console.error("Invalid API key. Check your environment variables.");
     }
   }
   ```
2. **Rotate Keys**
   Regenerate keys via provider portals.

**Section sources:**
- [README.md](file://README.md) (Setup instructions)

---

## **5. Logging and Debugging Tips**

### **5.1 Enabling Verbose Logging**
**For AI SDK:**
```typescript
import { createAI } from "ai";
const ai = createAI({
  provider: "openrouter",
  debug: true, // Logs requests/responses
});
```

**For Firecrawl:**
```typescript
const firecrawl = new Firecrawl({ apiKey: "...", debug: true });
```

**For Bun:**
```bash
bun --verbose index.ts
```

**Section sources:**
- [package.json](file://package.json) (Debugging dependencies)

---

### **5.2 Debugging CLI Arguments**
**Symptoms:**
- Arguments not parsed correctly by `commander`.

**Example:**
```bash
sayaclaw --mode agent --task "test"  # Fails silently
```

**Solutions:**
1. **Log Parsed Args**
   ```typescript
   import { program } from "commander";
   program.parse();
   console.log(program.opts()); // Debug output
   ```
2. **Validate Input**
   ```typescript
   if (!program.opts().task) {
     console.error("Error: --task is required");
     process.exit(1);
   }
   ```

**Section sources:**
- [package.json](file://package.json) (`commander`)

---

### **5.3 Inspecting Network Requests**
**Tools:**
- **Bun’s `--inspect` Flag**
  ```bash
  bun --inspect index.ts
  ```
  Open `chrome://inspect` in Chrome to debug network calls.
- **Proxy Tools**
  Use `mitmproxy` or `Charles` to intercept AI provider requests.

**Section sources:**
- [README.md](file://README.md) (Runtime context)

---

## **6. Frequently Asked Questions (FAQ)**

| **Question** | **Answer** |
|--------------|------------|
| **Q: Why does `bun install` fail with "Unsupported platform"?** | Ensure you’re on a supported OS (Linux/macOS). Bun does not support Windows natively. Use WSL or Docker. |
| **Q: How do I switch AI providers?** | Update the `provider` in `createAI()` (e.g., `"openrouter"`, `"google"`). Ensure the corresponding package is installed (e.g., `@ai-sdk/google`). |
| **Q: Telegram bot not responding.** | Check `TELEGRAM_BOT_TOKEN` in `.env`. Verify the bot is started with `sayaclaw --mode telegram`. |
| **Q: Firecrawl returns empty content.** | Ensure the target URL is publicly accessible. Check for `robots.txt` restrictions. |
| **Q: `TypeError: Cannot read property 'text' of undefined`** | The AI response may be malformed. Validate the output structure: `if (!result.text) throw new Error("Empty response");`. |
| **Q: How to reduce memory usage?** | Limit concurrent operations (e.g., `p-limit`), avoid caching large responses, and use streaming for AI outputs. |

---

## **7. Error Flow Diagram**

```mermaid
graph TB
    A[Installation Error] --> A1[Dependency Conflict]
    A --> A2[Node.js/Bun Version]
    A --> A3[Permission Error]

    B[Runtime Error] --> B1[Module Not Found]
    B --> B2[Type Error]
    B --> B3[AI SDK Failure]

    C[Performance Issue] --> C1[Memory Leak]
    C --> C2[Slow API]
    C --> C3[High CPU]

    D[AI Model Issue] --> D1[Timeout]
    D --> D2[Rate Limit]
    D --> D3[Invalid Key]

    E[Debugging] --> E1[Verbose Logging]
    E --> E2[CLI Debug]
    E --> E3[Network Inspection]

    A1 -->|bun install --force| A
    B1 -->|Reinstall deps| B
    C1 -->|Heap Snapshot| C
    D1 -->|Increase timeout| D
    E1 -->|Debug flag| E
```

**Section sources:**
- [package.json](file://package.json)
- [README.md](file://README.md)
```