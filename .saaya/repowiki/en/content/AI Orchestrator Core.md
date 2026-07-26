```markdown
<cite>
**Referenced Files in This Document**
- [package.json](file://package.json)
- [tsconfig.json](file://tsconfig.json)
</cite>

---

# AI Orchestrator Core

## Table of Contents
1. [Purpose and Scope](#1-purpose-and-scope)
2. [Key Features](#2-key-features)
3. [Internal Architecture](#3-internal-architecture)
4. [Configuration Options](#4-configuration-options)
5. [Example Use Cases](#5-example-use-cases)
6. [Performance Considerations](#6-performance-considerations)

---

## 1. Purpose and Scope
The **AI Orchestrator Core** is the central module of the Sayaclaw framework, designed to manage, route, and optimize interactions with multiple AI models, providers, and services. It abstracts complexity from downstream applications by providing a unified interface for AI operations, including model selection, load balancing, prompt engineering, and response aggregation.

### Core Responsibilities:
- **Model Abstraction**: Unified API for disparate AI providers (e.g., Google, OpenRouter).
- **Dynamic Routing**: Intelligent selection of models based on task requirements, cost, and performance.
- **Prompt Optimization**: Pre-processing and post-processing of prompts/responses.
- **Resource Management**: Efficient utilization of API quotas and rate limits.
- **Extensibility**: Plugin-based architecture for adding new providers or custom logic.

### Scope Boundaries:
- **In-Scope**: Model orchestration, request/response handling, provider integration.
- **Out-of-Scope**: Training custom models, low-level GPU optimization, or non-AI tasks (e.g., database operations).

**Section sources**:
- [package.json](file://package.json) (dependencies: `@ai-sdk/google`, `@openrouter/ai-sdk-provider`)

---

## 2. Key Features

### 2.1 Model Routing
Dynamically routes requests to the most suitable model based on:
- **Task Type**: Classification, generation, summarization, etc.
- **Cost Constraints**: Prioritizes cheaper models for non-critical tasks.
- **Performance Metrics**: Uses historical latency/accuracy data.
- **Fallback Logic**: Automatically retries with alternative models on failure.

**Example Routing Logic**:
```typescript
// Pseudocode for model selection
const selectModel = (task: Task, constraints: Constraints) => {
  const candidates = models.filter(m =>
    m.capabilities.includes(task.type) &&
    m.cost <= constraints.maxCost
  );
  return candidates.sort((a, b) =>
    b.accuracyScore - a.accuracyScore || a.latency - b.latency
  )[0];
};
```

### 2.2 Load Balancing
Distributes requests across providers to:
- Avoid rate limits (e.g., OpenRouter’s 60 RPM free tier).
- Optimize for geographic latency (e.g., route EU users to EU-hosted models).
- Balance cost vs. performance.

**Strategies**:
- **Round-Robin**: Simple cyclic distribution.
- **Weighted**: Prioritizes providers with higher quotas.
- **Least Load**: Routes to the provider with the fewest active requests.

### 2.3 Prompt Engineering
Enhances prompts via:
- **Templates**: Predefined structures for common tasks (e.g., `SUMMARIZE_TEMPLATE`).
- **Context Injection**: Dynamically adds relevant data (e.g., user history).
- **Validation**: Checks for prompt length, toxicity, or bias before submission.

**Example Template**:
```typescript
const TEMPLATES = {
  SUMMARIZE: (text: string, maxLength: number) =>
    `Summarize the following text in ${maxLength} words or less:\n\n${text}`,
};
```

### 2.4 Response Aggregation
Combines results from multiple models to:
- Improve accuracy via ensemble methods.
- Generate diverse outputs (e.g., for creative tasks).
- Cross-validate answers (e.g., for factual queries).

### 2.5 Provider Integration
Supports:
- **Google AI** (`@ai-sdk/google`): Vertex AI and PaLM models.
- **OpenRouter** (`@openrouter/ai-sdk-provider`): Access to 200+ models (e.g., Mistral, Llama).
- **Firecrawl** (`@mendable/firecrawl-js`): Web scraping and data extraction.

**Section sources**:
- [package.json](file://package.json) (dependencies)

---

## 3. Internal Architecture

### 3.1 High-Level Overview
The Orchestrator follows a **layered architecture** with clear separation of concerns:

```mermaid
graph TB
    A[Client Application] --> B[Orchestrator API]
    B --> C[Router]
    C --> D[Load Balancer]
    D --> E[Provider Pool]
    E --> F[Google AI]
    E --> G[OpenRouter]
    E --> H[Firecrawl]
    C --> I[Prompt Engine]
    C --> J[Response Aggregator]
    J --> K[Post-Processors]
```

### 3.2 Sub-Components

#### 3.2.1 **Router**
- **Input**: Task definition (e.g., `{ type: "summarize", text: "...", constraints: {...} }`).
- **Output**: Selected provider/model + optimized prompt.
- **Logic**:
  - Matches task to model capabilities.
  - Applies routing rules (e.g., "use `gpt-4` for complex tasks").
  - Falls back to cheaper models if primary fails.

#### 3.2.2 **Load Balancer**
- **Stateful**: Tracks active requests per provider.
- **Dynamic**: Adjusts weights based on real-time metrics (e.g., latency spikes).
- **Queue Management**: Buffers requests during rate limits.

#### 3.2.3 **Provider Pool**
- **Adapter Pattern**: Wraps each provider’s SDK (e.g., `@ai-sdk/google`) in a uniform interface.
- **Health Checks**: Periodically pings providers to verify availability.

**Example Adapter**:
```typescript
class OpenRouterAdapter implements AIProvider {
  async generate(prompt: string, options: GenerateOptions) {
    const response = await openrouter.generate({
      model: options.modelId,
      prompt,
      temperature: options.temperature,
    });
    return this.normalizeResponse(response);
  }
}
```

#### 3.2.4 **Prompt Engine**
- **Pre-Processing**:
  - Token counting (to avoid truncation).
  - Template application.
  - Context window optimization.
- **Post-Processing**:
  - Response parsing (e.g., JSON extraction).
  - Error handling (e.g., retry on `429 Too Many Requests`).

#### 3.2.5 **Response Aggregator**
- **Ensemble Methods**:
  - **Voting**: For classification tasks.
  - **Concatenation**: For creative tasks.
  - **Weighted Average**: For numerical outputs.

**Section sources**:
- [package.json](file://package.json) (dependencies: `ai`, `commander`)

---

## 4. Configuration Options

### 4.1 Environment Variables
| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `AI_PROVIDERS` | Comma-separated list of enabled providers (e.g., `google,openrouter`) | `all` | No |
| `OPENROUTER_API_KEY` | API key for OpenRouter | - | Yes (if OpenRouter is enabled) |
| `GOOGLE_AI_API_KEY` | API key for Google AI | - | Yes (if Google is enabled) |
| `MAX_CONCURRENT_REQUESTS` | Global rate limit | `10` | No |
| `FALLBACK_ENABLED` | Enable automatic fallback to other models | `true` | No |
| `LOG_LEVEL` | Logging verbosity (`debug`, `info`, `warn`, `error`) | `info` | No |

### 4.2 Configuration Files
Primary config file: `sayaclaw.config.json` (or `.ts` for TypeScript).

**Example Configuration**:
```json
{
  "providers": {
    "openrouter": {
      "apiKey": "${OPENROUTER_API_KEY}",
      "models": {
        "mistralai/mistral-7b": { "maxTokens": 4096, "priority": 1 },
        "anthropic/claude-3-haiku": { "maxTokens": 200000, "priority": 2 }
      }
    },
    "google": {
      "apiKey": "${GOOGLE_AI_API_KEY}",
      "models": {
        "gemini-1.5-pro": { "priority": 3 }
      }
    }
  },
  "routing": {
    "defaultModel": "mistralai/mistral-7b",
    "rules": [
      {
        "taskType": "summarize",
        "model": "anthropic/claude-3-haiku",
        "maxCost": 0.01
      }
    ]
  },
  "loadBalancing": {
    "strategy": "weighted",
    "weights": {
      "openrouter": 0.7,
      "google": 0.3
    }
  }
}
```

### 4.3 Dynamic Configuration
Override settings at runtime via the Orchestrator API:
```typescript
const orchestrator = new AIOrchestrator();
orchestrator.configure({
  providers: { openrouter: { models: { "new-model": { priority: 1 } } } },
});
```

**Section sources**:
- [tsconfig.json](file://tsconfig.json) (module resolution)

---

## 5. Example Use Cases

### 5.1 Multi-Model Summarization
**Goal**: Summarize a long document using the most cost-effective model that meets quality thresholds.

**Code**:
```typescript
import { AIOrchestrator } from "sayaclaw";

const orchestrator = new AIOrchestrator({
  providers: ["openrouter", "google"],
});

const document = "..."; // Long text
const summary = await orchestrator.summarize({
  text: document,
  maxLength: 200,
  minQualityScore: 0.8, // Reject low-confidence summaries
});
console.log(summary);
```

**Workflow**:
1. Router selects `anthropic/claude-3-haiku` (high quality, moderate cost).
2. Prompt Engine applies the `SUMMARIZE` template.
3. Load Balancer checks OpenRouter’s quota (OK).
4. Response Aggregator validates the output’s quality score.

### 5.2 Fallback Handling
**Scenario**: Primary model (`gpt-4`) fails due to rate limits.

**Code**:
```typescript
try {
  const response = await orchestrator.generate({
    prompt: "Explain quantum computing in simple terms.",
    model: "openai/gpt-4",
  });
} catch (error) {
  // Automatically retries with fallback model
  const fallbackResponse = await orchestrator.generate({
    prompt: "Explain quantum computing in simple terms.",
    fallback: true, // Enable fallback
  });
}
```

### 5.3 Batch Processing with Load Balancing
**Goal**: Process 100 prompts concurrently without hitting rate limits.

**Code**:
```typescript
const prompts = Array(100).fill("Translate this to French: Hello world");
const results = await orchestrator.batchGenerate({
  prompts,
  maxConcurrency: 5, // Parallel requests
});
```

**Section sources**:
- [package.json](file://package.json) (dependencies: `telegraf`, `telegraph` for batch examples)

---

## 6. Performance Considerations

### 6.1 Latency Optimization
| Technique | Description | Impact |
|-----------|-------------|--------|
| **Caching** | Cache frequent prompts/responses (e.g., via Redis) | Reduces API calls by ~30% for repeated queries |
| **Pre-Warming** | Initialize provider connections at startup | Cuts first-request latency by ~500ms |
| **Batching** | Group small requests into single API calls | Reduces overhead for high-volume tasks |

**Example Caching**:
```typescript
import { LRUCache } from "lru-cache";

const cache = new LRUCache<string, string>({ max: 1000 });
orchestrator.on("preGenerate", (prompt) => {
  const cached = cache.get(prompt);
  if (cached) return cached;
});
orchestrator.on("postGenerate", (prompt, response) => {
  cache.set(prompt, response);
});
```

### 6.2 Cost Control
- **Budget Tracking**: Monitor spending per provider/model.
- **Tiered Routing**: Use cheaper models for drafts, expensive ones for final outputs.
- **Token Optimization**: Truncate prompts/responses to minimize token usage.

**Example Budget Middleware**:
```typescript
let totalCost = 0;
orchestrator.on("postGenerate", (_, response, model) => {
  totalCost += model.costPerToken * response.tokensUsed;
  if (totalCost > 100) { // $100 budget
    throw new Error("Budget exceeded");
  }
});
```

### 6.3 Scalability
- **Horizontal Scaling**: Deploy multiple Orchestrator instances behind a load balancer.
- **Stateless Design**: Avoid in-memory state for easy scaling (use external stores like Redis).
- **Queue-Based Processing**: For high-volume tasks, use a queue (e.g., RabbitMQ) to decouple requests.

**Mermaid Sequence Diagram**:
```mermaid
sequenceDiagram
    Client->>LoadBalancer: /generate request
    LoadBalancer->>Orchestrator1: Route request
    Orchestrator1->>ProviderPool: Select model
    ProviderPool->>OpenRouter: Forward request
    OpenRouter-->>ProviderPool: Response
    ProviderPool-->>Orchestrator1: Normalized response
    Orchestrator1-->>LoadBalancer: Final response
    LoadBalancer-->>Client: Return
```

### 6.4 Monitoring and Observability
- **Metrics**: Track latency, error rates, and token usage (e.g., via Prometheus).
- **Logging**: Structured logs for debugging (e.g., `pino`).
- **Tracing**: Distributed tracing (e.g., OpenTelemetry) for complex workflows.

**Example Metrics**:
```typescript
import { collectDefaultMetrics } from "prom-client";

collectDefaultMetrics();
orchestrator.on("postGenerate", (_, response, model) => {
  latencyHistogram.observe(response.latency);
  tokenCounter.inc(response.tokensUsed, { model: model.id });
});
```

**Section sources**:
- [tsconfig.json](file://tsconfig.json) (strict mode for type safety in performance-critical paths)
```