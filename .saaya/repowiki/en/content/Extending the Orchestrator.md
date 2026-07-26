```markdown
# Extending the Sayaclaw AI Orchestrator

<cite>
**Referenced Files in This Document**
- [package.json](file://package.json)
- [tsconfig.json](file://tsconfig.json)
</cite>

---

## Table of Contents
1. [Introduction](#1-introduction)
2. [Architecture Overview](#2-architecture-overview)
3. [Adding New AI Model Providers](#3-adding-new-ai-model-providers)
4. [Implementing Custom Routing Logic](#4-implementing-custom-routing-logic)
5. [Plugin/Extension Architecture](#5-pluginextension-architecture)
6. [Modifying Core Orchestration Algorithms](#6-modifying-core-orchestration-algorithms)
7. [Testing New Integrations](#7-testing-new-integrations)
8. [Contribution Guidelines](#8-contribution-guidelines)
9. [Example: Adding a New LLM Provider](#9-example-adding-a-new-llm-provider)

---

## 1. Introduction
The Sayaclaw AI Orchestrator is a modular system designed to manage multiple AI model providers, routing logic, and orchestration workflows. This guide provides a comprehensive walkthrough for extending its functionality, whether you're adding new providers, customizing routing, or contributing to the core algorithms.

**Key Features:**
- Multi-provider AI model support (Google, OpenRouter, etc.)
- Modular TypeScript architecture
- Extensible plugin system
- Customizable orchestration logic

**Section sources**
- [package.json](file://package.json)
- [tsconfig.json](file://tsconfig.json)

---

## 2. Architecture Overview
The Orchestrator follows a layered architecture with clear separation of concerns:

```mermaid
graph TB
    A[Client Interface] --> B[Orchestrator Core]
    B --> C[Provider Manager]
    B --> D[Routing Engine]
    C --> E[AI Providers]
    D --> E
    E --> F[Google AI]
    E --> G[OpenRouter]
    E --> H[...Custom Providers]
    B --> I[Algorithm Layer]
    I --> J[Load Balancing]
    I --> K[Fallback Logic]
    I --> L[...Custom Algorithms]
```

### Core Components:
1. **Provider Manager**: Handles provider registration, initialization, and lifecycle.
2. **Routing Engine**: Implements logic for selecting providers based on criteria (cost, latency, capabilities).
3. **Orchestration Algorithms**: Core logic for request distribution, retries, and failovers.
4. **Plugin System**: Allows dynamic extension of functionality.

**Section sources**
- [package.json](file://package.json)

---

## 3. Adding New AI Model Providers
To add a new AI model provider (e.g., Anthropic, Cohere, or a custom API), follow these steps:

### Step 1: Install Required Dependencies
```bash
bun add @ai-sdk/anthropic  # Example for Anthropic
# OR for custom providers:
bun add axios  # If using REST APIs directly
```

### Step 2: Create a Provider Adapter
Providers must implement the `AIProvider` interface (inferred from `@ai-sdk` usage in dependencies):

```typescript
// src/providers/anthropic-provider.ts
import { createAnthropic } from '@ai-sdk/anthropic';
import type { AIProvider } from '../types/provider';

export const anthropicProvider: AIProvider = {
  id: 'anthropic',
  name: 'Anthropic',
  create: (config) => createAnthropic({
    apiKey: config.apiKey,
    // Other provider-specific configs
  }),
  models: ['claude-3-sonnet', 'claude-3-haiku'],
  capabilities: {
    supportsStreaming: true,
    supportsTools: true,
  },
};
```

### Step 3: Register the Provider
Add the provider to the `ProviderManager`:

```typescript
// src/manager/provider-manager.ts
import { anthropicProvider } from '../providers/anthropic-provider';

export class ProviderManager {
  private providers: Record<string, AIProvider> = {
    google: googleProvider,
    openrouter: openrouterProvider,
    anthropic: anthropicProvider,  // New provider
  };

  registerProvider(provider: AIProvider) {
    this.providers[provider.id] = provider;
  }
}
```

### Step 4: Update Configuration
Ensure the new provider is configurable via environment variables or config files:

```typescript
// src/config.ts
export interface OrchestratorConfig {
  providers: {
    anthropic?: {
      apiKey: string;
      defaultModel?: string;
    };
    // ... other providers
  };
}
```

**Section sources**
- [package.json](file://package.json)

---

## 4. Implementing Custom Routing Logic
The Orchestrator uses a routing engine to select providers based on criteria like cost, latency, or model capabilities.

### Step 1: Define Routing Criteria
Create a new routing strategy:

```typescript
// src/routing/strategies/cost-optimized.ts
import type { RoutingStrategy } from '../types';

export const costOptimizedStrategy: RoutingStrategy = {
  id: 'cost-optimized',
  name: 'Cost-Optimized Routing',
  selectProvider: async (context) => {
    const { providers, request } = context;
    // Filter providers that support the requested model
    const capableProviders = providers.filter(p =>
      p.models.includes(request.model)
    );
    // Sort by cost (assuming providers have a `costPerToken` field)
    return capableProviders.sort((a, b) =>
      (a.costPerToken || Infinity) - (b.costPerToken || Infinity)
    )[0];
  },
};
```

### Step 2: Register the Strategy
Add the strategy to the `RoutingEngine`:

```typescript
// src/routing/routing-engine.ts
import { costOptimizedStrategy } from './strategies/cost-optimized';

export class RoutingEngine {
  private strategies: Record<string, RoutingStrategy> = {
    default: defaultStrategy,
    costOptimized: costOptimizedStrategy,  // New strategy
  };

  setStrategy(strategyId: string) {
    if (!this.strategies[strategyId]) {
      throw new Error(`Strategy ${strategyId} not found`);
    }
    this.currentStrategy = this.strategies[strategyId];
  }
}
```

### Step 3: Configure the Orchestrator
Update the orchestrator to use the new strategy:

```typescript
// src/orchestrator.ts
const orchestrator = new Orchestrator({
  routing: {
    strategy: 'cost-optimized',
  },
});
```

**Section sources**
- [package.json](file://package.json)

---

## 5. Plugin/Extension Architecture
The Orchestrator supports plugins for adding functionality without modifying the core.

### Plugin Structure
A plugin is a class implementing the `OrchestratorPlugin` interface:

```typescript
// src/plugins/types.ts
export interface OrchestratorPlugin {
  id: string;
  name: string;
  initialize: (orchestrator: Orchestrator) => Promise<void>;
  cleanup?: () => Promise<void>;
}
```

### Example Plugin: Request Logging
```typescript
// src/plugins/request-logger.ts
import type { OrchestratorPlugin } from './types';
import type { Orchestrator } from '../orchestrator';

export class RequestLoggerPlugin implements OrchestratorPlugin {
  id = 'request-logger';
  name = 'Request Logger';

  async initialize(orchestrator: Orchestrator) {
    orchestrator.on('requestStart', (request) => {
      console.log(`[${this.id}] Request started:`, request.id);
    });
    orchestrator.on('requestEnd', (request, response) => {
      console.log(`[${this.id}] Request completed:`, {
        id: request.id,
        duration: response.duration,
      });
    });
  }
}
```

### Registering Plugins
```typescript
// src/orchestrator.ts
import { RequestLoggerPlugin } from './plugins/request-logger';

const orchestrator = new Orchestrator();
orchestrator.use(new RequestLoggerPlugin());
```

**Section sources**
- [package.json](file://package.json)

---

## 6. Modifying Core Orchestration Algorithms
The Orchestrator's core algorithms (e.g., load balancing, retries) can be customized.

### Example: Custom Load Balancing
Override the default `LoadBalancer` class:

```typescript
// src/algorithms/load-balancer.ts
import { BaseLoadBalancer } from './base-load-balancer';

export class CustomLoadBalancer extends BaseLoadBalancer {
  protected selectProvider(): string {
    // Custom logic: round-robin with health checks
    const healthyProviders = this.providers.filter(p =>
      this.healthChecks[p.id]?.isHealthy
    );
    this.lastIndex = (this.lastIndex + 1) % healthyProviders.length;
    return healthyProviders[this.lastIndex].id;
  }
}
```

### Integrate with Orchestrator
```typescript
// src/orchestrator.ts
import { CustomLoadBalancer } from './algorithms/load-balancer';

class Orchestrator {
  constructor() {
    this.loadBalancer = new CustomLoadBalancer(this.providerManager);
  }
}
```

**Section sources**
- [package.json](file://package.json)

---

## 7. Testing New Integrations
All extensions must include tests. Use Bun's built-in test runner.

### Example Test for a New Provider
```typescript
// tests/providers/anthropic-provider.test.ts
import { describe, expect, it } from 'bun:test';
import { anthropicProvider } from '../../src/providers/anthropic-provider';

describe('Anthropic Provider', () => {
  it('should initialize with valid API key', async () => {
    const provider = anthropicProvider.create({ apiKey: 'test-key' });
    expect(provider).toBeDefined();
  });

  it('should list available models', () => {
    expect(anthropicProvider.models).toContain('claude-3-sonnet');
  });
});
```

### Testing Routing Strategies
```typescript
// tests/routing/cost-optimized.test.ts
import { describe, expect, it } from 'bun:test';
import { costOptimizedStrategy } from '../../src/routing/strategies/cost-optimized';

describe('Cost-Optimized Routing', () => {
  it('should select the cheapest provider', async () => {
    const providers = [
      { id: 'a', costPerToken: 0.1, models: ['model1'] },
      { id: 'b', costPerToken: 0.05, models: ['model1'] },
    ];
    const request = { model: 'model1' };
    const selected = await costOptimizedStrategy.selectProvider({
      providers,
      request,
    });
    expect(selected.id).toBe('b');
  });
});
```

Run tests with:
```bash
bun test
```

**Section sources**
- [package.json](file://package.json)

---

## 8. Contribution Guidelines
### Code Style
- Use TypeScript with strict mode (as per `tsconfig.json`).
- Follow the existing code structure (e.g., `src/providers/`, `src/routing/`).
- Use `camelCase` for variables/functions and `PascalCase` for classes/types.

### Pull Request Process
1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/new-provider`).
3. Add tests for new functionality.
4. Ensure all tests pass (`bun test`).
5. Submit a PR with a clear description of changes.

### Commit Messages
Use [Conventional Commits](https://www.conventionalcommits.org/):
- `feat: add Anthropic provider`
- `fix: correct routing strategy selection`
- `docs: update extension guide`

**Section sources**
- [tsconfig.json](file://tsconfig.json)

---

## 9. Example: Adding a New LLM Provider
This section provides a complete example of adding a custom LLM provider (e.g., a hypothetical `MistralAI` provider).

### Step 1: Install Dependencies
```bash
bun add @ai-sdk/mistral
```

### Step 2: Create the Provider Adapter
```typescript
// src/providers/mistral-provider.ts
import { createMistral } from '@ai-sdk/mistral';
import type { AIProvider } from '../types/provider';

export const mistralProvider: AIProvider = {
  id: 'mistral',
  name: 'Mistral AI',
  create: (config) => createMistral({
    apiKey: config.apiKey,
    baseURL: config.baseURL || 'https://api.mistral.ai/v1',
  }),
  models: ['mistral-tiny', 'mistral-small', 'mistral-medium'],
  capabilities: {
    supportsStreaming: true,
    supportsTools: false,
  },
  costPerToken: 0.00025,  // Example cost
};
```

### Step 3: Register the Provider
```typescript
// src/manager/provider-manager.ts
import { mistralProvider } from '../providers/mistral-provider';

export class ProviderManager {
  private providers: Record<string, AIProvider> = {
    // ... existing providers
    mistral: mistralProvider,
  };
}
```

### Step 4: Add Configuration Support
```typescript
// src/config.ts
export interface OrchestratorConfig {
  providers: {
    // ... existing providers
    mistral?: {
      apiKey: string;
      baseURL?: string;
      defaultModel?: string;
    };
  };
}
```

### Step 5: Test the Provider
```typescript
// tests/providers/mistral-provider.test.ts
import { describe, expect, it } from 'bun:test';
import { mistralProvider } from '../../src/providers/mistral-provider';

describe('Mistral Provider', () => {
  it('should initialize with API key', () => {
    const provider = mistralProvider.create({ apiKey: 'test-key' });
    expect(provider).toBeDefined();
  });

  it('should have correct models', () => {
    expect(mistralProvider.models).toContain('mistral-small');
  });
});
```

### Step 6: Update Documentation
Add the new provider to the main documentation, including:
- Configuration options.
- Supported models.
- Usage examples.

**Section sources**
- [package.json](file://package.json)
- [tsconfig.json](file://tsconfig.json)
```