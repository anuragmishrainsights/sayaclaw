```markdown
<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [package.json](file://package.json)
- [tsconfig.json](file://tsconfig.json)
</cite>

---

# Getting Started with Sayaclaw AI Orchestrator

## Table of Contents
1. [Introduction](#1-introduction)
2. [Prerequisites](#2-prerequisites)
3. [Installation](#3-installation)
4. [Project Structure & Configuration](#4-project-structure--configuration)
5. [Running the Project](#5-running-the-project)
6. [Verifying the Setup](#6-verifying-the-setup)
7. [Next Steps](#7-next-steps)

---

## 1. Introduction
The **Sayaclaw AI Orchestrator** is a multi-modal AI-driven tool designed for task automation, intelligent planning, and interactive query resolution. It supports **CLI**, **Telegram Bot**, and **Autonomous Agent** modes, leveraging modern AI models (e.g., Google, OpenRouter) and web interaction tools like Firecrawl.

This guide provides a **step-by-step** setup for new developers, covering dependencies, configuration, and execution.

**Section sources**: [README.md](file://README.md)

---

## 2. Prerequisites
Before installing Sayaclaw, ensure your environment meets the following requirements:

### Required Software
| Tool       | Version       | Purpose                          | Verification Command          |
|------------|---------------|----------------------------------|-------------------------------|
| **Bun**    | ≥1.0.0        | Runtime (replaces Node.js/npm)  | `bun --version`               |
| **Git**    | ≥2.30.0       | Repository cloning               | `git --version`               |
| **TypeScript** | ≥5.0.0    | Type checking (peer dependency) | `tsc --version` (if installed globally) |

> **Note**: Sayaclaw uses **Bun** as its primary runtime (not Node.js/npm). Bun is a drop-in replacement for Node.js with built-in TypeScript support.

### Optional Tools
- **VS Code** (Recommended IDE)
  - Extensions: *ESLint*, *Prettier*, *TypeScript Toolbox*
- **Docker** (For containerized deployments)

**Section sources**: [README.md](file://README.md), [package.json](file://package.json)

---

## 3. Installation
Follow these steps to set up the project locally.

### Step 1: Clone the Repository
```bash
git clone https://github.com/your-repo/sayaclaw.git
cd sayaclaw
```
> Replace `your-repo` with the actual repository URL (e.g., `github.com/sayaclaw/sayaclaw`).

### Step 2: Install Dependencies
Sayaclaw uses **Bun** for dependency management. Run:
```bash
bun install
```
This installs all dependencies listed in [`package.json`](file://package.json), including:
- Core AI SDKs (`@ai-sdk/google`, `ai`)
- CLI tools (`@clack/core`, `commander`)
- Telegram integration (`telegraf`, `telegraph`)
- Web scraping (`@mendable/firecrawl-js`)

### Step 3: Verify Bun Lockfile
After installation, check for a `bun.lockb` file (Bun’s lockfile equivalent to `package-lock.json`). This ensures deterministic builds.

**Section sources**: [README.md](file://README.md), [package.json](file://package.json)

---

## 4. Project Structure & Configuration
Understand the key configuration files to customize the project.

### Key Files
```mermaid
graph TB
    A[package.json] -->|Defines| B[Dependencies]
    A -->|Scripts| C[bin/sayaclaw]
    D[tsconfig.json] -->|TypeScript| E[Compiler Options]
    D -->|Module| F[ESNext]
    G[src/] -->|Entry| H[index.ts]
```

### 4.1 `package.json` Configuration
- **`type: "module"`**: Uses ES Modules (ESM) syntax (`import/export`).
- **`module: "index.ts"`**: Entry point for the application.
- **`bin`**: Registers the `sayaclaw` CLI command globally when linked.
- **Peer Dependencies**:
  - Requires **TypeScript ≥5.0.0** (used for type checking in development).

**Example Dependency Tree**:
```mermaid
graph TD
    ai[ai@6.0.196] -->|Provider| google[@ai-sdk/google]
    ai -->|Provider| openrouter[@openrouter/ai-sdk-provider]
    cli[CLI] --> clack[@clack/core]
    cli --> prompts[@clack/prompts]
    telegram[Telegram] --> telegraf[telegraf]
    web[Web] --> firecrawl[@mendable/firecrawl-js]
```

### 4.2 `tsconfig.json` Deep Dive
The TypeScript configuration enforces **strict mode** and **modern JavaScript** features:

| Option                     | Value          | Purpose                                                                 |
|----------------------------|----------------|-------------------------------------------------------------------------|
| `target`                   | `ESNext`       | Compiles to latest ECMAScript.                                          |
| `module`                   | `Preserve`     | Retains `import/export` syntax (no transformation).                    |
| `moduleResolution`        | `bundler`      | Compatible with Bun’s ESM resolution.                                  |
| `strict`                   | `true`         | Enables all strict type-checking options.                              |
| `noEmit`                   | `true`         | Disables output (Bun handles transpilation).                           |
| `verbatimModuleSyntax`     | `true`         | Preserves exact import/export syntax (critical for ESM).               |
| `types`                    | `["bun"]`      | Includes Bun’s type definitions.                                      |

**Customization Tips**:
- To add **path aliases**, include:
  ```json
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  }
  ```

**Section sources**: [package.json](file://package.json), [tsconfig.json](file://tsconfig.json)

---

## 5. Running the Project
Sayaclaw supports **development** and **production** modes.

### 5.1 Development Mode
Run the project in **watch mode** (auto-reloads on changes):
```bash
bun run dev
```
> **Note**: If `dev` script is not defined in `package.json`, use:
> ```bash
> bun index.ts
> ```

### 5.2 Production Mode
Build and run the optimized version:
```bash
bun run build  # If a build script exists
bun index.ts   # Direct execution (Bun handles optimizations)
```

### 5.3 CLI Usage
After installation, link the binary for global access:
```bash
bun link
```
Then run:
```bash
sayaclaw --help
```
**Expected Output**:
```
Usage: sayaclaw [options] [command]

Options:
  -V, --version  output the version number
  -h, --help     display help for command

Commands:
  agent          Run in autonomous agent mode
  ask            Ask a question
  plan           Create a task plan
  telegram       Start Telegram bot
```

**Section sources**: [README.md](file://README.md), [package.json](file://package.json)

---

## 6. Verifying the Setup
Confirm the installation with these checks:

### Checklist
- [ ] **Dependencies Installed**:
  ```bash
  bun list
  ```
  > Should list all packages from [`package.json`](file://package.json).

- [ ] **TypeScript Compilation**:
  ```bash
  tsc --noEmit
  ```
  > Should pass without errors (if TypeScript is installed globally).

- [ ] **CLI Command**:
  ```bash
  which sayaclaw  # Linux/macOS
  or
  where sayaclaw # Windows (PowerShell)
  ```
  > Should return the path to the binary.

- [ ] **Telegram Bot (Optional)**:
  If testing Telegram mode, ensure:
  - A bot token is set in environment variables (`TELEGRAM_BOT_TOKEN`).
  - The bot is started with:
    ```bash
    bun index.ts telegram
    ```

**Section sources**: [README.md](file://README.md)

---

## 7. Next Steps
After successful setup, explore these features:

### 7.1 Operational Modes
| Mode      | Command               | Description                                  |
|-----------|-----------------------|----------------------------------------------|
| **Agent** | `sayaclaw agent`      | Autonomous task execution.                   |
| **Ask**   | `sayaclaw ask "..."`  | Direct Q&A with AI.                          |
| **Plan**  | `sayaclaw plan`       | Generate step-by-step task plans.            |
| **Telegram** | `sayaclaw telegram` | Launch the Telegram bot.                     |

### 7.2 Extending Functionality
- **Add a New AI Provider**:
  Install a new SDK (e.g., `@ai-sdk/anthropic`) and update the provider list in `src/providers/`.
- **Custom Tools**:
  Implement new tools in `src/tools/` (e.g., for GitHub API integration).
- **Configuration**:
  Use environment variables (e.g., `OPENAI_API_KEY`) for API keys.

### 7.3 Debugging
- **Logs**: Enable debug mode with:
  ```bash
  DEBUG=sayaclaw:* bun index.ts
  ```
- **Bun Inspector**:
  ```bash
  bun --inspect index.ts
  ```
  > Open `chrome://inspect` in Chrome to attach the debugger.

### 7.4 Deployment
- **Docker**:
  ```dockerfile
  FROM oven/bun:latest
  WORKDIR /app
  COPY . .
  RUN bun install
  CMD ["bun", "index.ts"]
  ```
- **Serverless**: Adapt for AWS Lambda or Cloudflare Workers (requires ESM support).

**Section sources**: [README.md](file://README.md)
```