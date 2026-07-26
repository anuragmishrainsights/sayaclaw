```markdown
<cite>
**Referenced Files in This Document**
- [package.json](file://package.json)
- [tsconfig.json](file://tsconfig.json)
- [README.md](file://README.md)
</cite>

---

# Configuration Guide for Sayaclaw AI Orchestrator

## Table of Contents
1. [Introduction](#1-introduction)
2. [Environment-Specific Configurations](#2-environment-specific-configurations)
3. [Customizing `package.json` Scripts](#3-customizing-packagejson-scripts)
4. [TypeScript Compiler Options (`tsconfig.json`)](#4-typescript-compiler-options-tsconfigjson)
5. [Managing Secrets and Sensitive Data](#5-managing-secrets-and-sensitive-data)
6. [Extending Configurations for New AI Models/Providers](#6-extending-configurations-for-new-ai-modelsproviders)
7. [Troubleshooting Common Configuration Errors](#7-troubleshooting-common-configuration-errors)

---

## 1. Introduction
This guide provides comprehensive instructions for configuring the **Sayaclaw AI Orchestrator**, covering environment setups, build scripts, TypeScript compiler options, secret management, and extensibility for new AI providers. The project uses **Bun** as its runtime and **TypeScript** for type safety.

**Key Components:**
- **Runtime:** Bun (ESM-first)
- **Language:** TypeScript (ESNext)
- **AI SDK:** `@ai-sdk/google`, `@openrouter/ai-sdk-provider`
- **CLI:** Commander.js
- **Telegram:** Telegraf

**Section sources**: [README.md](file://README.md), [package.json](file://package.json)

---

## 2. Environment-Specific Configurations
Sayaclaw supports **development (dev)**, **staging**, and **production (prod)** environments. Use environment variables to switch between configurations dynamically.

### 2.1 Environment Variables
Create a `.env` file in the project root with the following structure:

```env
# Environment
NODE_ENV=development  # or 'staging'/'production'

# AI Provider Keys
GOOGLE_AI_API_KEY=your_key_here
OPENROUTER_API_KEY=your_key_here
FIRECRAWL_API_KEY=your_key_here

# Telegram Bot (if used)
TELEGRAM_BOT_TOKEN=your_token_here
```

### 2.2 Environment Detection
Use `process.env.NODE_ENV` in your code to apply environment-specific logic. Example:

```typescript
const config = {
  dev: { debug: true, logLevel: 'verbose' },
  staging: { debug: false, logLevel: 'info' },
  prod: { debug: false, logLevel: 'error' },
}[process.env.NODE_ENV || 'dev'];
```

### 2.3 Environment-Specific Dependencies
Install dev-only dependencies (e.g., `@types/bun`) as `devDependencies` in `package.json`. Production dependencies (e.g., `ai`, `telegraf`) are listed under `dependencies`.

**Mermaid Diagram: Environment Workflow**
```mermaid
graph TB
    A[Development] -->|NODE_ENV=development| B[Debug Mode: ON]
    A --> C[Hot Reload: ON]
    D[Staging] -->|NODE_ENV=staging| E[Debug Mode: OFF]
    D --> F[Logging: Info]
    G[Production] -->|NODE_ENV=production| H[Debug Mode: OFF]
    G --> I[Logging: Error]
```

**Section sources**: [package.json](file://package.json), [README.md](file://README.md)

---

## 3. Customizing `package.json` Scripts
The `package.json` defines executable scripts for building, testing, and running Sayaclaw. Below are recommended additions:

### 3.1 Current Scripts
The project currently lacks explicit scripts. Add the following to `package.json`:

```json
"scripts": {
  "dev": "bun run --watch index.ts",
  "start": "bun run index.ts",
  "build": "tsc --noEmit",  // Type-check only (no emit due to Bun)
  "test": "bun test",
  "typecheck": "tsc --noEmit",
  "lint": "eslint . --ext .ts",
  "clean": "rm -rf dist node_modules"
}
```

### 3.2 Script Explanations
| Script       | Purpose                                                                 |
|--------------|-------------------------------------------------------------------------|
| `dev`        | Runs the app in watch mode (auto-reload on file changes).             |
| `start`      | Production execution.                                                   |
| `build`      | Type-checks without emitting files (Bun handles transpilation).        |
| `test`       | Runs tests using Bun’s built-in test runner.                           |
| `typecheck`  | Validates TypeScript types without compilation.                        |
| `lint`       | Runs ESLint (if configured).                                            |
| `clean`      | Removes build artifacts and `node_modules`.                            |

### 3.3 Customizing for New Features
To add a new mode (e.g., `plan`), extend the `bin` field and scripts:

```json
"bin": {
  "sayaclaw": "./index.ts",
  "sayaclaw-plan": "./modes/plan.ts"
},
"scripts": {
  "plan": "bun run modes/plan.ts"
}
```

**Section sources**: [package.json](file://package.json)

---

## 4. TypeScript Compiler Options (`tsconfig.json`)
The `tsconfig.json` is optimized for **Bun** and **ESM**. Below is a breakdown of key options and their impact:

### 4.1 Core Compiler Options
| Option                          | Value          | Impact                                                                                     |
|---------------------------------|----------------|--------------------------------------------------------------------------------------------|
| `target`                        | `ESNext`       | Uses latest JS features.                                                                   |
| `module`                        | `Preserve`     | Preserves import/export syntax for Bun.                                                     |
| `moduleResolution`              | `bundler`      | Required for ESM and Bun compatibility.                                                    |
| `moduleDetection`               | `force`        | Ensures all files are treated as modules.                                                   |
| `jsx`                           | `react-jsx`    | Supports JSX (though not used in Sayaclaw, may be useful for future UI components).         |
| `allowJs`                       | `true`         | Allows importing `.js` files.                                                               |
| `types`                         | `["bun"]`      | Includes Bun type definitions.                                                             |

### 4.2 Strictness and Best Practices
| Option                          | Value          | Impact                                                                                     |
|---------------------------------|----------------|--------------------------------------------------------------------------------------------|
| `strict`                        | `true`         | Enables all strict type-checking options.                                                  |
| `skipLibCheck`                  | `true`         | Skips type-checking of declaration files (improves build speed).                          |
| `noFallthroughCasesInSwitch`    | `true`         | Ensures `switch` cases are exhaustive.                                                     |
| `noUncheckedIndexedAccess`      | `true`         | Adds `undefined` to index signatures (e.g., `obj[key]` returns `T \| undefined`).          |
| `noImplicitOverride`            | `true`         | Requires `override` keyword for class method overrides.                                    |

### 4.3 Bundler Mode Options
| Option                          | Value          | Impact                                                                                     |
|---------------------------------|----------------|--------------------------------------------------------------------------------------------|
| `verbatimModuleSyntax`          | `true`         | Preserves exact import/export syntax (critical for ESM).                                    |
| `allowImportingTsExtensions`    | `true`         | Allows importing `.ts` files directly (useful for Bun).                                    |
| `noEmit`                        | `true`         | Disables emitting output files (Bun handles transpilation at runtime).                     |

### 4.4 Recommended Adjustments
- **For Production:**
  Disable `allowJs` if not needed to reduce bundle size.
  ```json
  "allowJs": false
  ```
- **For Testing:**
  Enable `noUnusedLocals` and `noUnusedParameters` to catch dead code.
  ```json
  "noUnusedLocals": true,
  "noUnusedParameters": true
  ```

**Section sources**: [tsconfig.json](file://tsconfig.json)

---

## 5. Managing Secrets and Sensitive Data
Never hardcode API keys or sensitive data in source files. Use environment variables and `.gitignore`.

### 5.1 `.gitignore` Rules
Ensure the following are ignored:
```
.env
.env.*
*.key
*.pem
```

### 5.2 Loading Secrets
Use `process.env` to access secrets. Example:

```typescript
import { Google } from '@ai-sdk/google';

const google = new Google({
  apiKey: process.env.GOOGLE_AI_API_KEY,
});
```

### 5.3 Secret Management Tools
| Tool               | Use Case                                                                 |
|--------------------|--------------------------------------------------------------------------|
| **dotenv**         | Loads `.env` files in development.                                       |
| **Bun’s `process.env`** | Built-in support for environment variables.                            |
| **Vault/Parameter Store** | For production (AWS Secrets Manager, HashiCorp Vault).                |

### 5.4 Example: Secure Configuration
```typescript
// config.ts
export const config = {
  ai: {
    google: process.env.GOOGLE_AI_API_KEY,
    openrouter: process.env.OPENROUTER_API_KEY,
  },
  telegram: {
    token: process.env.TELEGRAM_BOT_TOKEN,
  },
};
```

**Section sources**: [README.md](file://README.md)

---

## 6. Extending Configurations for New AI Models/Providers
Sayaclaw uses the [`ai`](https://github.com/vercel/ai) SDK, which supports multiple providers. To add a new provider:

### 6.1 Install the Provider
```bash
bun add @ai-sdk/anthropic  # Example: Adding Anthropic
```

### 6.2 Update `package.json`
```json
"dependencies": {
  "@ai-sdk/anthropic": "^1.0.0"
}
```

### 6.3 Configure the Provider
```typescript
// ai/providers.ts
import { Anthropic } from '@ai-sdk/anthropic';
import { createOpenAI } from '@ai-sdk/openai';

export const anthropic = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY,
});

export const openai = createOpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});
```

### 6.4 Integrate with Sayaclaw
```typescript
// ai/client.ts
import { createAI } from 'ai';
import { anthropic, openai } from './providers';

export const ai = createAI({
  providers: [anthropic, openai],
});
```

### 6.5 Mermaid Diagram: Provider Integration
```mermaid
sequenceDiagram
    participant User
    participant Sayaclaw
    participant AI_SDK
    participant Provider

    User->>Sayaclaw: Request (e.g., "Plan a task")
    Sayaclaw->>AI_SDK: Initialize with Provider
    AI_SDK->>Provider: Send Prompt
    Provider-->>AI_SDK: Response
    AI_SDK-->>Sayaclaw: Processed Output
    Sayaclaw-->>User: Result
```

**Section sources**: [package.json](file://package.json), [README.md](file://README.md)

---

## 7. Troubleshooting Common Configuration Errors

### 7.1 TypeScript Errors
| Error | Cause | Solution |
|-------|-------|----------|
| `Cannot use 'import' outside a module` | `module` not set to `Preserve` or `ESNext` in `tsconfig.json`. | Ensure `"module": "Preserve"` and `"type": "module"` in `package.json`. |
| `Property 'X' does not exist on type 'Y'` | Missing type definitions. | Install `@types/Y` or extend the type. |
| `Experimental support for decorators is a TypeScript experiment` | Decorators not enabled. | Add `"experimentalDecorators": true` to `tsconfig.json`. |

### 7.2 Bun-Specific Errors
| Error | Cause | Solution |
|-------|-------|----------|
| `Error: Cannot find module 'X'` | Module not installed or incorrect import path. | Run `bun install` and verify the import path. |
| `SyntaxError: Cannot use 'import' in CommonJS` | Mixed ESM/CJS modules. | Ensure all dependencies support ESM or use dynamic imports. |
| `Bun runtime not found` | Bun not installed. | Install Bun: `curl -fsSL https://bun.sh/install | bash` |

### 7.3 AI Provider Errors
| Error | Cause | Solution |
|-------|-------|----------|
| `Invalid API key` | Missing or incorrect API key. | Verify `.env` file and restart the app. |
| `Provider not found` | Provider not registered in `ai` client. | Add the provider to `createAI({ providers: [...] })`. |
| `Rate limit exceeded` | Too many requests to the provider. | Implement retry logic or upgrade your plan. |

### 7.4 Environment Errors
| Error | Cause | Solution |
|-------|-------|----------|
| `NODE_ENV is not defined` | Missing `.env` file or `dotenv` not loaded. | Create `.env` or load it manually: `import 'dotenv/config'`. |
| `Process exited with code 1` | Unhandled exception. | Check logs and validate environment variables. |

### 7.5 Debugging Tips
1. **Enable Debug Logs:**
   ```typescript
   console.log({ env: process.env.NODE_ENV, keys: Object.keys(process.env) });
   ```
2. **Validate `tsconfig.json`:**
   ```bash
   tsc --noEmit
   ```
3. **Check Bun Version:**
   ```bash
   bun --version
   ```

**Section sources**: [tsconfig.json](file://tsconfig.json), [package.json](file://package.json)
```