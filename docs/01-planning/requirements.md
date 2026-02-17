# TinyClaw - Requirements

**SDLC Version**: 6.0.6
**Stage**: 01 - PLANNING
**Status**: Active
**Authority**: CTO Approved

---

## Core Requirements

### Multi-Agent Management
- Run multiple AI agents simultaneously with isolated workspaces
- Each agent has independent configuration (provider, model, system prompt)
- Route messages to specific agents via `@agent_id` syntax
- Default agent fallback when no routing prefix

### Multi-Channel Support
- Discord direct messages
- WhatsApp messages (via WhatsApp Web.js)
- Telegram messages (via Bot API)
- Unified message format across all channels
- File exchange (incoming/outgoing) for all channels

### Team Collaboration
- Agent-to-agent communication via `[@teammate: message]` tags
- Parallel fan-out to multiple teammates
- Conversation tracking with loop prevention (max 50 messages)
- Shared context delivery for multi-agent messages

### Queue System
- File-based message queue (no external dependencies)
- Atomic operations via `fs.renameSync`
- States: `incoming/` -> `processing/` -> `outgoing/`
- Parallel agent processing, sequential per-agent message handling

### Runtime
- tmux-based persistent sessions
- Auto-build TypeScript on start
- Heartbeat monitoring
- Hot-reload configuration (re-read on every message)

## User Stories

1. As a developer, I want to start a multi-agent setup with one command (`tinyclaw start`)
2. As a user, I want to message my AI assistant from Discord, WhatsApp, or Telegram
3. As a user, I want to route messages to specific agents using `@agent` syntax
4. As a developer, I want agents to collaborate by tagging teammates
5. As a developer, I want to add new channels without modifying core logic
6. As a user, I want agents to handle file attachments (images, documents)
7. As a developer, I want per-agent provider and model configuration
8. As a user, I want a pairing system to control who can access my agents
