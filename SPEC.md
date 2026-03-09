# 🦞 Lobster Control Panel - Technical Specification

> **Status:** Draft v0.1 - Ready for Claude Code to extend
> **Last Updated:** 2026-03-09

---

## 🎯 Project Overview

The **Lobster Control Panel** is a real-time monitoring and control dashboard for OpenClaw - an AI assistant that runs locally on a machine. It provides visibility into active agents, job queues, token usage, and allows direct command input.

### Current Deployment

- **Dashboard:** https://lobster-control-panel.netlify.app
- **GitHub:** https://github.com/bensblueprints/lobster-panel
- **Host:** `superadmin@Linux` (Ubuntu desktop)

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    Lobster Control Panel                        │
│                   (Netlify Static Site)                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐ │
│  │  Stats   │  │  Agents   │  │  Queue   │  │  Chat Input  │ │
│  └──────────┘  └──────────┘  └──────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼ (REST/WebSocket - Future)
                    ┌─────────────────────┐
                    │   OpenClaw Gateway  │
                    │   (localhost:8080)  │
                    └─────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
   ┌─────────┐         ┌─────────────┐       ┌─────────┐
   │  Adam   │         │  Subagents   │       │ External │
   │ (Main)  │         │ (Research,  │       │   APIs   │
   │         │         │  Content)   │       │(Publora)│
   └─────────┘         └─────────────┘       └─────────┘
```

---

## 🔌 API Endpoints (OpenClaw Gateway)

The OpenClaw Gateway exposes these endpoints for external integration:

### Session Management

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/sessions` | GET | List all active sessions |
| `/api/sessions/:id` | GET | Get session details |
| `/api/sessions` | POST | Create new session |

### Subagent Management

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/subagents` | GET | List all subagents |
| `/api/subagents` | POST | Spawn new subagent |
| `/api/subagents/:id` | DELETE | Kill subagent |
| `/api/subagents/:id/steer` | POST | Send message to subagent |

### System Status

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/status` | GET | Full system status |
| `/api/metrics` | GET | Token usage, costs, uptime |

### Messaging

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/message` | POST | Send message to main agent |
| `/api/webhook` | POST | Webhook for external triggers |

---

## 🤖 Agent Types

### 1. Adam (Main Agent)
- **Role:** Primary interface
- **Status:** Always waiting for input
- **Channel:** Telegram (`@upvotethat`)
- **Capabilities:** Full access to all tools

### 2. Director of Operations
- **Role:** Job routing & orchestration
- **Status:** Always running when system active
- **Function:** Routes tasks to specialist agents

### 3. Research Specialist
- **Role:** Web research, documentation
- **Status:** On-demand
- **Use Case:** Fact-finding, learning about topics

### 4. Content Writer
- **Role:** Social media, blog posts
- **Status:** On-demand
- **Use Case:** Generating posts for Threads, Twitter

---

## 📊 Data Models

### Agent Object
```json
{
  "id": "string",
  "name": "string",
  "role": "string",
  "status": "active|idle|running",
  "emoji": "string",
  "task": "string",
  "tokens": "number",
  "runtime": "string",
  "desc": "string"
}
```

### Job Queue Item
```json
{
  "id": "string",
  "priority": "high|medium|low",
  "title": "string",
  "agent": "string",
  "status": "queued|running|completed",
  "createdAt": "timestamp"
}
```

### Usage Metrics
```json
{
  "tokensToday": "number",
  "spendToday": "number",
  "tokensMonth": "number",
  "spendMonth": "number",
  "limit": "number"
}
```

---

## 🔐 Credentials (Stored in Workspace)

| Service | Location | Status |
|---------|----------|--------|
| GitHub | `_agents/secrets.json` | Token: `ghp_ugf0Qsj4TEui...` |
| Netlify | CLI auth | Token: `nfp_ekNM8DPaU9...` |
| Publora API | `_agents/secrets.json` | Key: `sk_mmicz1hr_23c...` |
| OpenClaw | Local gateway | Running on port 8080 |

---

## 🛠️ Tech Stack

- **Dashboard:** HTML, CSS, Vanilla JS, Chart.js
- **Hosting:** Netlify (CI/CD from GitHub)
- **AI Model:** MiniMax-M2.5 (default), Groq models available
- **Channels:** Telegram (primary), Discord, WhatsApp ready
- **Social API:** Publora (Threads, Instagram, Facebook posting)

---

## 📋 Current Features

### ✅ Implemented

1. **Real-time Stats Display**
   - Active agent count
   - Token usage (daily/monthly)
   - Spend tracking
   - Uptime counter

2. **Agent Workforce Grid**
   - Card view for each agent
   - Status indicators (active/idle/running)
   - Token consumption per agent
   - Runtime tracking

3. **Director of Operations Panel**
   - Job queue visualization
   - Priority indicators (high/medium/low)
   - Assignment tracking

4. **Token Usage Chart**
   - Daily token consumption (bar)
   - Spend overlay (line)
   - 7-day rolling view

5. **Command Interface**
   - Chat input to send commands to Adam
   - Message history

6. **Adam Status Banner**
   - Always shows "Waiting for input"
   - Last command preview

---

## 🚧 TODO / Next Steps

### High Priority

- [ ] **Real-time Data Integration**
  - Connect dashboard to OpenClaw API
  - Fetch actual agent statuses
  - Update job queue dynamically

- [ ] **WebSocket Support**
  - Real-time updates without refresh
  - Live agent status changes

- [ ] **GitHub OAuth**
  - User login to dashboard
  - Personal agent management

### Medium Priority

- [ ] **Multi-channel Support**
  - Display status across all connected platforms
  - Telegram, Discord, WhatsApp

- [ ] **Advanced Metrics**
  - Per-agent cost breakdown
  - Response time tracking
  - Error rate monitoring

- [ ] **Alerting**
  - Token limit warnings
  - Agent failure notifications

### Low Priority

- [ ] **Custom Branding**
  - User-defined logo/colors
  - Custom domain support

- [ ] **Plugin System**
  - Extendable agent types
  - Custom integrations

---

## 🔗 External Integrations

### Publora (Social Posting)
- **Purpose:** Post to Threads, Instagram, Facebook
- **API Key:** Stored in `_agents/secrets.json`
- **Endpoint:** `https://api.publora.io/v1/*`
- **Doc:** https://docs.publora.io

### GitHub
- **Purpose:** Repository management, deployment
- **Token:** [PLACEHOLDER - REDACTED]
- **Org:** bensblueprints

### Netlify
- **Purpose:** Static hosting, CI/CD
- **Team:** rootaccess
- **Site:** lobster-control-panel

---

## 📁 File Structure

```
/home/superadmin/.openclaw/workspace/
├── agent-dashboard/
│   └── index.html          # Main dashboard
├── _agents/
│   ├── secrets.json        # API keys (private!)
│   ├── content-agent/
│   │   └── drafts_queue.md
│   └── research-agent/
├── memory/
│   └── 2026-03-09.md      # Session notes
├── SKILL.md               # OpenClaw skills
├── SOUL.md                # Agent persona
├── USER.md                # User preferences
├── IDENTITY.md            # Agent identity
└── TOOLS.md               # Tool configurations
```

---

## 🤝 Contributing

1. **Extend the Dashboard:** Edit `agent-dashboard/index.html`
2. **Add New Agents:** Update the `agents` array in JavaScript
3. **Connect Real Data:** Replace static data with API calls to OpenClaw gateway
4. **Deploy:** Changes to `main` branch auto-deploy to Netlify

---

## 📞 Quick Commands

```bash
# Check OpenClaw status
openclaw status

# Start gateway
openclaw gateway start

# List sessions
openclaw sessions list

# Spawn subagent
openclaw agent spawn --role research --label my-research-agent
```

---

*This spec is a living document. Update as the system evolves.*
