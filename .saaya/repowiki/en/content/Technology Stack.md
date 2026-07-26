```markdown
<cite>
**Referenced Files in This Document**
- [package.json](file://package.json)
- [tsconfig.json](file://tsconfig.json)
</cite>

---

# Technology Stack

## Table of Contents
1. [Core Languages](#1-core-languages)
2. [Frameworks & Libraries](#2-frameworks--libraries)
3. [Build Tools](#3-build-tools)
4. [AI/ML Dependencies](#4-aiml-dependencies)
5. [Infrastructure](#5-infrastructure)
6. [Development Tools](#6-development-tools)

---

## 1. Core Languages

### TypeScript (v5.x)
- **Purpose**: Primary language for the project, providing static typing, modern JavaScript features, and tooling support.
- **Justification**:
  - **Type Safety**: Reduces runtime errors via compile-time checks.
  - **ESNext Compatibility**: Aligns with `tsconfig.json`'s `"target": "ESNext"` and `"lib": ["ESNext"]`, enabling cutting-edge JS features (e.g., top-level `await`, optional chaining).
  - **Module System**: Uses `"module": "Preserve"` and `"moduleResolution": "bundler"` to support ES Modules (ESM) natively, critical for Bun runtime compatibility.
  - **Strict Mode**: Enabled via `"strict": true` in `tsconfig.json`, enforcing best practices (e.g., `noImplicitAny`, `strictNullChecks`).

**Section sources**
- [tsconfig.json](file://tsconfig.json)
- [package.json](file://package.json) (peer dependency on TypeScript ^5)

---

## 2. Frameworks & Libraries

### Core Dependencies
| Library | Version | Purpose | Justification |
|---------|---------|---------|---------------|
| [`ai`](https://github.com/vercel/ai) | ^6.0.196 | AI SDK for multi-provider LLM integration | Unified interface for AI providers (Google, OpenRouter). Simplifies prompt engineering and streaming responses. |
| [`@ai-sdk/google`](https://github.com/vercel/ai) | ^3.0.80 | Google AI provider for `ai` SDK | Enables access to Google's Vertex AI models (e.g., Gemini) via a standardized API. |
| [`@openrouter/ai-sdk-provider`](https://github.com/openrouter/ai-sdk-provider) | ^2.9.0 | OpenRouter provider for `ai` SDK | Aggregates 100+ LLMs (e.g., Mistral, Llama) under a single API key, reducing vendor lock-in. |
| [`@mendable/firecrawl-js`](https://github.com/mendableai/firecrawl) | ^4.25.2 | Web scraping & data extraction | Crawls websites and returns structured data (HTML, Markdown, or cleaned text) for AI processing. |
| [`telegraf`](https://telegraf.js.org) | ^4.16.3 | Telegram Bot Framework | Modular, promise-based library for building Telegram bots. Chosen for its TypeScript-first design and middleware support. |
| [`telegraph`](https://github.com/telegraf/telegraph) | ^0.8.22 | Telegraph API client | Publishes content to [Telegraph](https://telegra.ph) (a minimalist publishing platform). Used for generating shareable AI outputs. |
| [`commander`](https://github.com/tj/commander.js) | ^15.0.0 | CLI Framework | Robust argument parsing for the `sayaclaw` binary (defined in `package.json`'s `"bin"`). Supports subcommands and help generation. |
| [`@clack/core`](https://github.com/natemoo-re/clack) | ^1.4.0 | CLI UI Components | Part of the Clack ecosystem for building interactive prompts (e.g., spinners, progress bars). |
| [`@clack/prompts`](https://github.com/natemoo-re/clack) | ^1.5.0 | Interactive Prompts | Provides `text()`, `select()`, and `confirm()` for user input in CLI workflows. |
| [`chalk`](https://github.com/chalk/chalk) | ^5.6.2 | Terminal Styling | Colors and styles CLI output (e.g., success/error messages). |
| [`figlet`](https://github.com/patorjk/figlet.js) | ^1.11.0 | ASCII Art | Renders stylized text banners (e.g., project logo in CLI). |
| [`marked`](https://github.com/markedjs/marked) | ^18.0.5 | Markdown Parser | Converts Markdown to HTML/terminal-friendly output. |
| [`marked-terminal`](https://github.com/markedjs/marked-terminal) | ^7.3.0 | Terminal Markdown Renderer | Extends `marked` to support ANSI colors and tables in terminals. |
| [`diff`](https://github.com/kpdecker/jsdiff) | ^9.0.0 | Text Diffing | Computes differences between strings (e.g., for AI-generated content comparisons). |

### Dependency Graph
```mermaid
graph TB
    ai[ai SDK] --> google[Google Provider]
    ai --> openrouter[OpenRouter Provider]
    firecrawl[Firecrawl] --> web[Web Scraping]
    telegraf[Telegraf] --> bot[Telegram Bot]
    telegraph[Telegraph] --> publish[Content Publishing]
    commander[Commander] --> cli[CLI Interface]
    clack[Clack] --> prompts[Interactive Prompts]
    chalk[Chalk] --> style[Terminal Styling]
    marked[Marked] --> md[Markdown Parsing]
    marked-terminal[Marked Terminal] --> terminal[Terminal Rendering]
```

**Section sources**
- [package.json](file://package.json) (dependencies)

---

## 3. Build Tools

### TypeScript Configuration (`tsconfig.json`)
- **Key Settings**:
  - **Module System**:
    - `"module": "Preserve"`: Retains original module syntax (ESM) for Bun compatibility.
    - `"moduleResolution": "bundler"`: Required for ESM projects using bundlers (e.g., Bun, esbuild).
    - `"allowImportingTsExtensions": true`: Allows direct imports of `.ts` files (useful for monorepos).
  - **Type Checking**:
    - `"strict": true`: Enables all strict type-checking options.
    - `"noUncheckedIndexedAccess": true`: Forces explicit handling of potentially `undefined` index accesses.
    - `"noFallthroughCasesInSwitch": true`: Prevents accidental fallthrough in `switch` statements.
  - **Output**:
    - `"noEmit": true`: Disables compilation output (reliant on Bun’s native TypeScript support).

- **Justification**:
  - **Bun Optimization**: Settings like `"verbatimModuleSyntax": true` and `"types": ["bun"]` ensure seamless integration with the [Bun runtime](https://bun.sh), which natively executes TypeScript.
  - **Future-Proofing**: `"target": "ESNext"` ensures compatibility with the latest JavaScript features without transpilation overhead.

### Runtime: Bun
- **Implied Usage**: The project uses Bun (evidenced by `"@types/bun": "latest"` in `devDependencies` and `"types": ["bun"]` in `tsconfig.json`).
- **Justification**:
  - **Performance**: Bun’s JavaScript/TypeScript runtime is significantly faster than Node.js for many tasks.
  - **Native ESM**: Supports ES Modules natively, aligning with the project’s `"type": "module"` in `package.json`.
  - **Built-in Tooling**: Replaces `tsc` (TypeScript compiler) and `nodemon` with a single runtime.

**Section sources**
- [tsconfig.json](file://tsconfig.json)
- [package.json](file://package.json)

---

## 4. AI/ML Dependencies

### Multi-Provider AI Integration
The project leverages the [`ai`](https://github.com/vercel/ai) SDK as a unified interface for Large Language Models (LLMs), abstracting provider-specific implementations. Key providers:

1. **Google Vertex AI** (`@ai-sdk/google` v3.0.80)
   - **Models**: Access to Google’s Gemini models.
   - **Use Case**: High-accuracy text generation, code completion, and multimodal tasks.

2. **OpenRouter** (`@openrouter/ai-sdk-provider` v2.9.0)
   - **Models**: 100+ LLMs (e.g., Mistral-7B, Llama 3, Claude 3).
   - **Use Case**: Cost-effective, provider-agnostic AI inference.

3. **Firecrawl** (`@mendable/firecrawl-js` v4.25.2)
   - **Purpose**: Web scraping and data extraction for AI context.
   - **Features**:
     - HTML-to-Markdown conversion.
     - Clean text extraction (removes ads, boilerplate).
     - JavaScript rendering (headless browser support).

### Workflow Diagram
```mermaid
sequenceDiagram
    participant User
    participant CLI
    participant AI_SDK
    participant Google
    participant OpenRouter
    participant Firecrawl

    User->>CLI: Input command (e.g., "summarize URL")
    CLI->>Firecrawl: Scrape webpage
    Firecrawl-->>CLI: Return cleaned Markdown
    CLI->>AI_SDK: Send prompt + context
    AI_SDK->>Google: Request completion (Gemini)
    alt Fallback
        AI_SDK->>OpenRouter: Request completion (Mistral)
    end
    OpenRouter/Google-->>AI_SDK: Return response
    AI_SDK-->>CLI: Streamed output
    CLI->>User: Display result
```

**Section sources**
- [package.json](file://package.json) (AI-related dependencies)

---

## 5. Infrastructure

### Runtime Environment
- **Bun**: Serves as the primary runtime (implied by `devDependencies` and `tsconfig.json`).
  - **Justification**:
    - **Speed**: Bun’s JavaScript engine (JavaScriptCore) and native TypeScript support reduce startup time.
    - **Simplicity**: Eliminates the need for separate build steps (e.g., `tsc` + `node`).

### Deployment Considerations
- **Telegram Bot Hosting**:
  - The `telegraf` library suggests the bot may be deployed to:
    - **Serverless**: AWS Lambda, Cloudflare Workers (via Bun’s WASM support).
    - **Containers**: Docker (though not explicitly configured in the provided files).
- **Telegraph Publishing**:
  - Content generated by the AI is published to [Telegraph](https://telegra.ph), a stateless platform requiring no backend infrastructure.

**Note**: No explicit Docker/Kubernetes configurations are present in the referenced files, but the project’s modular design (ESM, Bun) supports containerization.

**Section sources**
- [package.json](file://package.json) (runtime hints)

---

## 6. Development Tools

### Testing & Linting
- **Current State**: No explicit testing/linting tools are listed in `package.json`. However, the project’s strict TypeScript configuration (`"strict": true`) serves as a primary linting mechanism.
- **Recommended Additions**:
  - **Testing**: [`bun:test`](https://bun.sh/docs/runtime/test) (Bun’s built-in test runner) or [`vitest`](https://vitest.dev).
  - **Linting**: [`eslint`](https://eslint.org) with [`@typescript-eslint`](https://typescript-eslint.io) for advanced rules.
  - **Formatting**: [`prettier`](https://prettier.io) for consistent code style.

### Dev Dependencies
| Tool | Version | Purpose |
|------|---------|---------|
| [`@types/bun`](https://github.com/DefinitelyTyped/DefinitelyTyped) | `latest` | Type definitions for Bun’s native APIs (e.g., `Bun.file`, `Bun.spawn`). |
| [`@types/marked-terminal`](https://github.com/DefinitelyTyped/DefinitelyTyped) | ^6.1.1 | Type definitions for `marked-terminal`. |

**Section sources**
- [package.json](file://package.json) (devDependencies)
- [tsconfig.json](file://tsconfig.json) (strict type-checking flags)
```