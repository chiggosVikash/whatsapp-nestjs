# whatsapp-nestjs skill

A Claude skill for integrating WhatsApp Business messaging into NestJS backends using **ParivartanX** as the WhatsApp API gateway.

## Supported Editors

| Editor | Setup |
|--------|-------|
| **Google Antigravity** | ✅ Native skill loading (`.agent/skills/` or `~/.gemini/antigravity-cli/skills/`) |
| Claude Code | ✅ Native skill loading |
| Cursor | ✅ Via `.cursor/rules/` |
| Windsurf | ✅ Via `.windsurf/rules/` |
| GitHub Copilot | ✅ Via `copilot-instructions.md` |
| Zed | ✅ Via `.zed/settings.json` |
| Aider | ✅ Via `--read` flag |
| Continue.dev | ✅ Via `.continue/config.json` |
| JetBrains AI | ✅ Via prompt library |
| Claude.ai Web | ✅ Via Project Instructions |

👉 **[Full Installation Guide →](./INSTALLATION.md)**

---

## What this skill does

When loaded, this skill guides Claude through producing a fully working `WhatsappModule` with:

- **Outbound messaging** — plain text, pre-approved templates, OTP convenience wrapper
- **Inbound webhooks** — Meta verification challenge + HMAC-SHA256 signature verification
- **Async queue processing** — BullMQ with 3 retries and exponential backoff
- **Event-driven dispatch** — EventEmitter2 integration for clean domain decoupling

## Skill structure

```
whatsapp-nestjs/
├── SKILL.md                          # Main skill instructions (loaded by Claude)
├── INSTALLATION.md                   # Editor-specific setup guide
└── references/
    ├── env-template.md               # .env template + validation checklist
    ├── parivartanx-payload.md        # Inbound/outbound payload shapes
    └── testing-examples.md           # Jest unit tests (AAA pattern)
```

## When Claude uses this skill

This skill triggers when you mention any of:

- "add WhatsApp", "integrate WhatsApp", "WhatsApp NestJS"
- "send WhatsApp message", "WhatsApp OTP", "WhatsApp notifications"
- "WhatsApp webhook", "WhatsApp approval flow", "send template message"
- "WhatsApp queue", "ParivartanX WhatsApp"

## Tech stack covered

| Layer | Technology |
|-------|-----------|
| HTTP client | `@nestjs/axios` |
| Queue | `@nestjs/bullmq` + BullMQ + Redis |
| Events | `@nestjs/event-emitter` (EventEmitter2) |
| Auth | `@nestjs/config` + ParivartanX `X-API-Key` |
| Security | HMAC-SHA256 with `timingSafeEqual` |
| Testing | Jest + AAA pattern |

---

Built for [ParivartanX](https://parivartanx.com) — WhatsApp Business API automation platform.
