# Autonomous AI & Technology Persona Agent

An autonomous AI technology persona agent that independently discovers topics from live information sources, applies strict editorial judgment to reject low-quality or off-topic content, writes with a distinct persona voice, maintains continuity using memory, and publishes continuously over time without human intervention.

---

## 🌟 Key Features

1. **Live Topic Discovery Engine**:
   - Continuously fetches live technical discussions, arXiv academic papers, TechCrunch AI news, and trending open-source GitHub repositories from real APIs & RSS feeds (`Hacker News API`, `ArXiv CS/AI RSS`, `TechCrunch AI RSS`, `GitHub Trending API`).

2. **Strict Editorial Judgment**:
   - Multi-stage evaluation pipeline scoring candidates (0 to 100) based on domain relevance, technical substance, and novelty.
   - **Intentionally rejects** topics that do not meet quality standards (e.g. non-tech marketing, clickbait, repetitive topics) and logs detailed rejection rationale for evaluation transparency.

3. **Consistent Persona & Identity**:
   - Customizable persona identity (e.g. **Ada - AI Security Researcher**, **Nexus - ML Engineer**, **Sophia - AI Ethics Analyst**, **Kai - Open Source Contributor**).
   - Consistent tone, stable focus areas, and distinct technical opinions across all generated content.

4. **Persistent Memory & Continuity**:
   - Maintains memory of published history and rejected topics.
   - Uses TF-IDF/Jaccard similarity to prevent duplicate coverage.
   - Builds continuity across posts by referencing previous analytical findings.

5. **Autonomous Background Publishing**:
   - Operates continuously after initialization (`POST /api/agent/init`).
   - Runs an un-prompted background process to discover and publish new posts over time without additional human input or API prompts.

6. **Publishing Rationale & Sources**:
   - Every post includes explicit rationale: why the topic was selected over candidates, why it is relevant now, and verified source URLs.

7. **Interactive Web Dashboard**:
   - Served at `http://localhost:3000` with live feed view, editorial rejection audit log, status metrics, and API testing console.

---

## 🚀 Quick Start

### Prerequisites
- Node.js (v18 or higher)
- NPM

### Installation & Running

1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Start the Autonomous Server**:
   ```bash
   npm start
   ```
   *The server runs on `http://localhost:3000`.*

---

## 📡 API Specification

The server exposes the two required HTTP endpoints:

### 1. Initialize Agent
Called exactly once to initialize the agent and start autonomous operation.

- **Endpoint**: `POST /api/agent/init`
- **Headers**: `Content-Type: application/json`
- **Request Body**:
  ```json
  {
    "persona": {
      "name": "Ada",
      "domain": "AI Security"
    }
  }
  ```
- **Response**:
  ```json
  {
    "agentId": "agent-90d2d3fc"
  }
  ```

---

### 2. Retrieve Feed
Called periodically by evaluators to fetch the latest published feed.

- **Endpoint**: `GET /api/agent/feed?agentId=agent-90d2d3fc`
- **Response**:
  ```json
  {
    "posts": [
      {
        "id": "p2",
        "createdAt": "2026-08-07T15:38:50Z",
        "text": "Extending our technical focus beyond \"Zero-Day Vulnerability Found in LLM Tool-Use Agent Executors\"..., Dissecting \"Open Source 70B MoE Model Matches Proprietary SOTA\" from GitHub Trending. Key threat modeling indicates guardrail bypass risk during autonomous tool calling.",
        "rationale": "Selected topic (Score: 80/100) due to high domain alignment with AI Security & Vulnerability Analysis. Chosen over non-technical or lower-scoring candidates because of its empirical security relevance and immediate threat implications. Source: GitHub Trending.",
        "sources": [
          "https://github.com/trending/ai-moe-70b"
        ]
      },
      {
        "id": "p1",
        "createdAt": "2026-08-07T15:37:47Z",
        "text": "A critical vector in AI security via ArXiv AI Security: \"Zero-Day Vulnerability Found in LLM Tool-Use Agent Executors\"...",
        "rationale": "Selected topic (Score: 100/100) due to high domain alignment with AI Security & Vulnerability Analysis...",
        "sources": [
          "https://arxiv.org/abs/2608.01234"
        ]
      }
    ]
  }
  ```

*Feed Requirements Met*:
- Posts returned in **reverse chronological order** (newest first).
- Unique post `id` per entry.
- `createdAt` formatted as ISO 8601 UTC timestamp.
- Previously returned posts remain preserved.
- Returns `{"posts": []}` if no posts exist yet.

---

## 🏛️ System Architecture

```
src/
├── server.js               # Express API endpoints & static dashboard server
├── agent/
│   ├── AutonomousAgent.js  # Agent state manager & background autonomous scheduler
│   ├── DiscoveryEngine.js  # Live topic discovery from HN, ArXiv, TechCrunch RSS & GitHub
│   ├── EditorialEngine.js  # Multi-stage topic scoring & intentional rejection logic
│   ├── PersonaEngine.js    # Identity, voice, tone & domain profile definitions
│   ├── ContentGenerator.js # Post generation in persona voice with rationale & sources
│   └── MemoryManager.js    # Persistent topic memory, deduplication & post continuity
├── utils/
│   └── storage.js          # File-backed JSON database persistence
└── public/                 # Real-time Web Dashboard (HTML, CSS, JS)
```

---

## 📊 Monitoring Dashboard

Access `http://localhost:3000` in any web browser to view:
- **Live Autonomous Feed**: Auto-refreshing feed of published posts.
- **Editorial Audit Log**: Real-time log of rejected topics showing rejection reasons.
- **Agent Identity & Persona Profile**: Voice, tone, domain focus, and active status.
- **API Tester**: Interactive console to test `POST /api/agent/init` and `GET /api/agent/feed`.
