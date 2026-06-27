# Environment Variables Template

Copy these into your `.env` file and fill in the values.

```env
# ──────────────────────────────────────────────────────────
# ParivartanX WhatsApp API Configuration
# ──────────────────────────────────────────────────────────

# Base URL for the ParivartanX WhatsApp API
# Production: https://api.parivartanx.com
WHATSAPP_API_BASE_URL=https://api.parivartanx.com

# API key for authenticating with ParivartanX
# Obtain from: ParivartanX Dashboard → API Keys
WHATSAPP_API_KEY=

# Session ID for the WhatsApp Business phone number
# Obtain from: ParivartanX Dashboard → Sessions
WHATSAPP_SESSION_ID=

# Default template name used for OTP authentication messages
# Must be pre-approved in WhatsApp Business Manager
WHATSAPP_DEFAULT_TEMPLATE=authentication_v1

# ──────────────────────────────────────────────────────────
# Webhook Security
# ──────────────────────────────────────────────────────────

# Token used for Meta webhook subscription verification (GET challenge)
# Set this to any random string, then use the same value when
# configuring the webhook URL in ParivartanX / Meta dashboard
WHATSAPP_WEBHOOK_VERIFY_TOKEN=

# Secret key for HMAC-SHA256 webhook signature verification (POST callbacks)
# Set this in ParivartanX dashboard under webhook settings
# If empty, signature verification is bypassed (development only!)
WHATSAPP_WEBHOOK_SECRET=

# ──────────────────────────────────────────────────────────
# Redis (Required for BullMQ)
# ──────────────────────────────────────────────────────────

# BullMQ requires a Redis connection for the whatsapp-queue
# These are typically already configured in your NestJS project
REDIS_HOST=localhost
REDIS_PORT=6379
```

## Configuration Registration

Register these in your NestJS `configuration.ts`:

```typescript
// config/configuration.ts
export default () => ({
  // ... other config ...

  whatsapp: {
    baseUrl: process.env.WHATSAPP_API_BASE_URL,
    apiKey: process.env.WHATSAPP_API_KEY,
    sessionId: process.env.WHATSAPP_SESSION_ID,
    defaultTemplate: process.env.WHATSAPP_DEFAULT_TEMPLATE,
    webhookVerifyToken: process.env.WHATSAPP_WEBHOOK_VERIFY_TOKEN,
    webhookSecret: process.env.WHATSAPP_WEBHOOK_SECRET,
  },
});
```

## Validation Checklist

Before deploying, verify:

- [ ] `WHATSAPP_API_KEY` is set and valid
- [ ] `WHATSAPP_SESSION_ID` matches an active session in ParivartanX
- [ ] `WHATSAPP_DEFAULT_TEMPLATE` is approved in WhatsApp Business Manager
- [ ] `WHATSAPP_WEBHOOK_VERIFY_TOKEN` matches the value configured in the webhook URL registration
- [ ] `WHATSAPP_WEBHOOK_SECRET` matches the value in ParivartanX webhook settings
- [ ] Redis is running and accessible at `REDIS_HOST:REDIS_PORT`
- [ ] Your webhook URL is publicly accessible (not localhost) in production
