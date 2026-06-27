# whatsapp-nestjs skill

A Claude skill for integrating WhatsApp Business messaging into NestJS backends using **ParivartanX** as the WhatsApp API gateway.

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
└── references/
    ├── env-template.md               # .env template + validation checklist
    ├── parivartanx-payload.md        # Inbound/outbound payload shapes
    └── testing-examples.md           # Jest unit test examples (AAA pattern)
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

## Installation

Copy the `whatsapp-nestjs/` folder into your Claude skills directory (typically `~/.claude/skills/`).

---

Built for [ParivartanX](https://parivartanx.com) — WhatsApp Business API automation platform.
