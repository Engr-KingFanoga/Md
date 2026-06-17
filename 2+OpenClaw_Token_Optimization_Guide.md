# 🚀 OpenClaw Token Optimization Guide
## Reduce Your AI Costs by 97%

---

# Introduction

If you've been running OpenClaw and watching your API bills climb, you're not alone.

The default configuration prioritizes capability over cost. That means you're probably burning tokens on routine tasks that don’t need expensive models.

This guide covers four key optimizations:

- Session Initialization → Stop loading 50KB of history on every message
- Model Routing → Use Haiku for routine tasks, Sonnet only when needed
- Heartbeat to Ollama → Move checks to a free local LLM
- Rate Limits & Budgets → Prevent runaway automation

---

# Part 1 – Session Initialization

## System Prompt Rule

SESSION INITIALIZATION RULE:

On every session start:

1. Load ONLY:
   - SOUL.md
   - USER.md
   - IDENTITY.md
   - memory/YYYY-MM-DD.md (if exists)

2. DO NOT auto-load:
   - MEMORY.md
   - Session history
   - Prior messages
   - Previous tool outputs

3. When user asks about context:
   - memory_search()
   - memory_get() snippet only

4. Update memory/YYYY-MM-DD.md with:
   - work done
   - decisions
   - leads
   - blockers
   - next steps

---

# Part 2 – Model Routing

Config: `~/.openclaw/openclaw.json`

```json
{
  "agents": {
    "defaults": {
      "model": { "primary": "anthropic/claude-haiku-4-5" },
      "models": {
        "anthropic/claude-sonnet-4-5": { "alias": "sonnet" },
        "anthropic/claude-haiku-4-5": { "alias": "haiku" }
      }
    }
  }
}
```

Routing rule:

Default → Haiku
Switch to Sonnet only for architecture, security, debugging, complex reasoning

---

# Part 3 – Heartbeat to Ollama

Install:

```bash
ollama pull qwen3:4b
```

Config:

```json
"heartbeat": {
  "every": "1h",
  "model": "ollama/qwen3:4b",
  "session": "main"
}
```

---

# Part 4 – Rate Limits

```text
- 5s between API calls
- 10s between searches
- max 5 searches per batch
- batch similar work
- DAILY BUDGET: $5
- MONTHLY BUDGET: $200
```

---

# Part 5 – Workspace Templates

## SOUL.md

```md
# SOUL.md
Core principles and operating rules
Default: Haiku
Sonnet only when necessary
```

## USER.md

```md
# USER.md
Name:
Timezone:
Mission:
```

---

# Part 6 – Prompt Caching

Enable:

```json
"cache": {
  "enabled": true,
  "ttl": "5m",
  "priority": "high"
}
```

Cache:

- system prompts
- SOUL.md
- USER.md
- docs

Don't cache:

- daily memory
- tool outputs
- recent messages

---

# Monitoring

```bash
openclaw shell
session_status
```

Look for:

- context 2–8KB
- Haiku default
- Ollama heartbeat
- cache hits > 80%

---

# Quick Checklist

☐ Session rule added  
☐ Model routing configured  
☐ Ollama installed  
☐ Rate limits added  
☐ SOUL.md + USER.md created  
☐ Prompt caching enabled  

---

# Bottom Line

Smart prompts + smart routing + local heartbeat + caching

**Will make it cheap**
