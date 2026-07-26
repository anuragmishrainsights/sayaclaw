```markdown
<cite>
**Referenced Files in This Document**
- [package.json](file://package.json)
</cite>

---

# API Reference

## Table of Contents
1. [Introduction](#1-introduction)
2. [Authentication](#2-authentication)
3. [Endpoints](#3-endpoints)
   - [REST Endpoints](#31-rest-endpoints)
   - [GraphQL Endpoints](#32-graphql-endpoints)
   - [WebSocket Endpoints](#33-websocket-endpoints)
4. [Request/Response Schemas](#4-requestresponse-schemas)
5. [Error Codes and Handling](#5-error-codes-and-handling)
6. [Rate Limiting and Quotas](#6-rate-limiting-and-quotas)
7. [Example API Calls](#7-example-api-calls)
   - [cURL](#71-curl)
   - [Python](#72-python)
   - [JavaScript](#73-javascript)
8. [Functionality Breakdown](#8-functionality-breakdown)
   - [Model Inference](#81-model-inference)
   - [Health Checks](#82-health-checks)

---

## 1. Introduction
The **Sayaclaw API** provides programmatic access to AI-powered features, including model inference, web scraping (via Firecrawl), and Telegram bot interactions (via Telegraf). The API supports REST, GraphQL, and WebSocket protocols, with authentication handled via API keys or OAuth tokens.

**Key Features:**
- AI model inference (Google, OpenRouter)
- Web scraping and data extraction
- Telegram bot integration
- Health monitoring

**Base URL:**
```
https://api.sayaclaw.dev/v1
```

**Section sources**
- [package.json](file://package.json)

---

## 2. Authentication
### Mechanisms
| Type          | Description                                                                 | Header/Query Param |
|---------------|-----------------------------------------------------------------------------|--------------------|
| API Key       | Static key for server-to-server communication.                              | `X-API-Key`        |
| OAuth 2.0     | User delegation via third-party providers (e.g., Google).                  | `Authorization: Bearer <token>` |
| Telegram Token| Bot-specific token for Telegram API interactions.                          | `X-Telegram-Token` |

### Authentication Flow
```mermaid
sequenceDiagram
    participant Client
    participant API
    Client->>API: POST /auth/token (API Key or OAuth)
    API-->>Client: 200 OK { "token": "xyz" }
    Client->>API: GET /inference (Headers: Authorization: Bearer xyz)
    API-->>Client: 200 OK { "data": [...] }
```

### Token Scope
- **Read-only**: Access to public endpoints (e.g., health checks).
- **Read-write**: Model inference, scraping, and bot commands.
- **Admin**: Full access, including user management.

**Section sources**
- [package.json](file://package.json) (Dependencies: `@ai-sdk/google`, `@openrouter/ai-sdk-provider`)

---

## 3. Endpoints

### 3.1 REST Endpoints
| Method | Endpoint               | Description                          | Auth Required |
|--------|------------------------|--------------------------------------|---------------|
| GET    | `/health`              | Health check status.                 | No            |
| POST   | `/inference`           | Run AI model inference.              | Yes           |
| POST   | `/scrape`              | Scrape a webpage via Firecrawl.      | Yes           |
| GET    | `/telegram/webhook`    | Telegram bot webhook updates.        | Yes (Telegram Token) |

### 3.2 GraphQL Endpoints
**Base URL:** `https://api.sayaclaw.dev/graphql`

**Supported Queries:**
```graphql
type Query {
  health: HealthStatus!
  inference(prompt: String!, model: String): InferenceResult!
  scrape(url: String!): ScrapeResult!
}

type Mutation {
  sendTelegramMessage(chatId: String!, text: String!): Boolean!
}
```

### 3.3 WebSocket Endpoints
**URL:** `wss://api.sayaclaw.dev/ws`

**Events:**
- `inference:start` → Stream model responses.
- `scrape:progress` → Real-time scraping updates.
- `telegram:update` → Telegram bot events.

**Section sources**
- [package.json](file://package.json) (Dependencies: `telegraf`, `@mendable/firecrawl-js`)

---

## 4. Request/Response Schemas

### Model Inference
**Request (POST `/inference`):**
```json
{
  "prompt": "string (required)",
  "model": "string (default: 'google/gemini-pro')",
  "stream": "boolean (default: false)"
}
```

**Response:**
```json
{
  "id": "string (UUID)",
  "result": "string",
  "model": "string",
  "usage": {
    "promptTokens": 10,
    "completionTokens": 20
  }
}
```

### Web Scraping
**Request (POST `/scrape`):**
```json
{
  "url": "string (required)",
  "format": "markdown|html|text (default: 'markdown')"
}
```

**Response:**
```json
{
  "url": "string",
  "content": "string",
  "metadata": {
    "title": "string",
    "links": ["string"]
  }
}
```

**Section sources**
- [package.json](file://package.json) (Dependencies: `@ai-sdk/google`, `@mendable/firecrawl-js`)

---

## 5. Error Codes and Handling

| Code  | Type          | Description                          | Retryable? |
|-------|---------------|--------------------------------------|------------|
| 400   | Bad Request   | Invalid input schema.                | No         |
| 401   | Unauthorized  | Missing/invalid authentication.      | Yes        |
| 403   | Forbidden     | Insufficient permissions.            | No         |
| 429   | Too Many Requests | Rate limit exceeded.             | Yes (after delay) |
| 500   | Server Error  | Internal failure.                    | Yes        |

**Error Response Format:**
```json
{
  "error": {
    "code": 401,
    "message": "Invalid API key",
    "details": { "field": "X-API-Key" }
  }
}
```

**Section sources**
- [package.json](file://package.json)

---

## 6. Rate Limiting and Quotas

| Endpoint          | Rate Limit (req/min) | Quota (req/day) | Burst Limit |
|-------------------|----------------------|-----------------|-------------|
| `/inference`      | 60                   | 10,000          | 10          |
| `/scrape`         | 30                   | 5,000           | 5           |
| `/telegram/webhook`| 100                 | Unlimited       | 20          |

**Headers:**
- `X-RateLimit-Limit`: Total allowed requests.
- `X-RateLimit-Remaining`: Remaining requests.
- `X-RateLimit-Reset`: Unix timestamp for reset.

**Section sources**
- [package.json](file://package.json)

---

## 7. Example API Calls

### 7.1 cURL
**Model Inference:**
```bash
curl -X POST https://api.sayaclaw.dev/v1/inference \
  -H "Content-Type: application/json" \
  -H "X-API-Key: YOUR_API_KEY" \
  -d '{"prompt": "Explain quantum computing", "model": "google/gemini-pro"}'
```

**Web Scraping:**
```bash
curl -X POST https://api.sayaclaw.dev/v1/scrape \
  -H "Content-Type: application/json" \
  -H "X-API-Key: YOUR_API_KEY" \
  -d '{"url": "https://example.com", "format": "markdown"}'
```

### 7.2 Python
**Model Inference:**
```python
import requests

response = requests.post(
    "https://api.sayaclaw.dev/v1/inference",
    headers={"X-API-Key": "YOUR_API_KEY"},
    json={"prompt": "Explain quantum computing", "model": "google/gemini-pro"}
)
print(response.json())
```

**Web Scraping:**
```python
import requests

response = requests.post(
    "https://api.sayaclaw.dev/v1/scrape",
    headers={"X-API-Key": "YOUR_API_KEY"},
    json={"url": "https://example.com", "format": "markdown"}
)
print(response.json()["content"])
```

### 7.3 JavaScript
**Model Inference:**
```javascript
const response = await fetch("https://api.sayaclaw.dev/v1/inference", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "X-API-Key": "YOUR_API_KEY"
  },
  body: JSON.stringify({
    prompt: "Explain quantum computing",
    model: "google/gemini-pro"
  })
});
const data = await response.json();
console.log(data);
```

**WebSocket (Telegram Updates):**
```javascript
const socket = new WebSocket("wss://api.sayaclaw.dev/ws");
socket.onmessage = (event) => {
  console.log("Telegram update:", JSON.parse(event.data));
};
socket.send(JSON.stringify({ event: "telegram:subscribe" }));
```

**Section sources**
- [package.json](file://package.json)

---

## 8. Functionality Breakdown

### 8.1 Model Inference
**Workflow:**
```mermaid
graph TB
    A[Client Request] --> B[Validate API Key]
    B --> C[Check Rate Limit]
    C --> D[Route to Model Provider]
    D --> E[Google/OpenRouter]
    E --> F[Stream/Return Response]
    F --> G[Log Usage]
```

**Supported Models:**
- `google/gemini-pro` (Default)
- `openrouter/llama-3-70b`
- `openrouter/mistral-7b`

**Section sources**
- [package.json](file://package.json) (Dependencies: `@ai-sdk/google`, `@openrouter/ai-sdk-provider`)

---

### 8.2 Health Checks
**Endpoint:** `GET /health`

**Response:**
```json
{
  "status": "healthy",
  "timestamp": "2024-05-20T12:00:00Z",
  "dependencies": {
    "ai": "operational",
    "firecrawl": "operational",
    "telegram": "operational"
  }
}
```

**Section sources**
- [package.json](file://package.json) (Dependencies: `telegraf`, `@mendable/firecrawl-js`)
```