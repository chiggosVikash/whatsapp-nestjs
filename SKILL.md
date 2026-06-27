---
name: whatsapp-nestjs
description: >
  Integrate WhatsApp messaging into a NestJS backend using ParivartanX as the
  WhatsApp gateway. Covers outbound messaging (text, templates, OTP), inbound
  webhook ingestion with HMAC signature verification, BullMQ async queue
  processing, and event-driven notification fan-out via EventEmitter2.
  Trigger on: "add WhatsApp", "send WhatsApp message", "WhatsApp OTP",
  "WhatsApp notifications", "WhatsApp webhook", "WhatsApp approval flow",
  "integrate WhatsApp", "send template message", "WhatsApp queue",
  "ParivartanX WhatsApp", "WhatsApp NestJS". Use this skill aggressively
  whenever any WhatsApp integration is mentioned alongside NestJS, even if
  the user just says "add WhatsApp to my backend".
---

# WhatsApp NestJS Integration Skill

Integrate WhatsApp Business messaging into any NestJS backend using
**ParivartanX** as the WhatsApp API gateway. This skill produces a fully
working `WhatsappModule` with outbound messaging, inbound webhooks, async
queue processing, and event-driven notification dispatch.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        NestJS Application                       │
│                                                                 │
│  ┌──────────────┐    EventEmitter2     ┌─────────────────────┐  │
│  │ Domain Module │───(domain.event)────▶│ NotificationsListener│  │
│  │ (Auth, News,  │                     │                     │  │
│  │  CRM, etc.)   │                     │  Enqueues jobs to   │  │
│  └──────────────┘                     │  BullMQ whatsapp-   │  │
│                                        │  queue              │  │
│                                        └────────┬────────────┘  │
│                                                 │               │
│                                                 ▼               │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    BullMQ: whatsapp-queue                 │   │
│  │  Jobs: send-whatsapp | send-template | process-webhook   │   │
│  └──────────────────┬──────────────────────┬────────────────┘   │
│                     │                      │                    │
│                     ▼                      ▼                    │
│  ┌──────────────────────┐   ┌──────────────────────────────┐   │
│  │  WhatsappProcessor   │   │  WhatsappWebhookService      │   │
│  │  (WorkerHost)        │   │  (handleWebhookPayload)      │   │
│  └──────────┬───────────┘   └──────────────────────────────┘   │
│             │                                                   │
│             ▼                                                   │
│  ┌──────────────────────┐                                      │
│  │  WhatsappService     │◄──── HTTP calls to ParivartanX API   │
│  │  (sendText,          │                                      │
│  │   sendTemplate,      │                                      │
│  │   sendOtpMessage)    │                                      │
│  └──────────────────────┘                                      │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  WhatsappWebhookController                               │   │
│  │  GET  /webhook/whatsapp  ← Meta verification challenge   │   │
│  │  POST /webhook/whatsapp  ← Inbound message callbacks     │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

**Dependency chain:** `Domain → Event → Listener → Queue → Processor → WhatsappService → API`

---

## Prerequisites

```bash
npm install @nestjs/axios @nestjs/bullmq bullmq @nestjs/event-emitter
```

Also required: `@nestjs/config`, running **Redis**, **ParivartanX** account with API key and session ID.

---

## Implementation Steps

### Step 1: Configuration

```typescript
// config/configuration.ts
export default () => ({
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

See `references/env-template.md` for the full `.env` template and validation checklist.

---

### Step 2: WhatsApp Module

```typescript
// modules/whatsapp/whatsapp.module.ts
@Module({
  imports: [
    HttpModule,
    BullModule.registerQueue(WHATSAPP_QUEUE_CONFIG),
  ],
  controllers: [WhatsappWebhookController],
  providers: [WhatsappService, WhatsappWebhookService],
  exports: [WhatsappService, WhatsappWebhookService],
})
export class WhatsappModule {}
```

---

### Step 3: WhatsApp Service (Outbound Messaging)

| Method | Purpose | ParivartanX Endpoint |
|--------|---------|---------------------|
| `sendText(destination, text)` | Send plain text message | `POST /api/project/v1/messages` |
| `sendTemplate(destination, templateName, params[], headerImageUrl?)` | Send pre-approved template | `POST /api/project/v1/messages/send-template` |
| `sendOtpMessage(destination, otp)` | Convenience wrapper for OTP template | Delegates to `sendTemplate` |

**Critical patterns:**

```typescript
// Branded type — normalizes 10-digit Indian numbers to 91XXXXXXXXXX
export type PhoneNumber = string & { readonly _brand: 'PhoneNumber' };

export const toPhoneNumber = (phone: string): PhoneNumber => {
  const clean = phone.replace(/\D/g, '');
  if (clean.length === 10) return `91${clean}` as PhoneNumber;
  return clean as PhoneNumber;
};

// Auth header — ParivartanX uses X-API-Key, NOT Bearer token
private get headers() {
  return { 'Content-Type': 'application/json', 'X-API-Key': this.apiKey };
}
```

Every outbound message requires a `sessionId` field. Log `error.response.data` on failure, then re-throw for BullMQ retries.

---

### Step 4: Template Constants

```typescript
// modules/whatsapp/constants/whatsapp-templates.constant.ts
export const WHATSAPP_TEMPLATES = {
  AUTHENTICATION: { OTP: 'authentication_v1' },
  UTILITY: {
    KYC_APPROVED: 'kyc_approved_v1',
    KYC_REJECTED: 'kyc_rejected_v1',
    ENQUIRY_NEW: 'enquiry_new_v1',
    LEAD_ASSIGNED: 'lead_assigned_v1',
  },
  MARKETING: { PROMOTIONAL_OFFER: 'promo_offer_v1' },
  INTERACTIVE: { NEWS_PREVIEW: 'article_review_v1' },
} as const;
```

Template names must exactly match those approved in WhatsApp Business Manager.

---

### Step 5: BullMQ Queue Configuration

```typescript
// modules/whatsapp/constants/whatsapp-queue.constant.ts
export const WHATSAPP_QUEUE_CONFIG = {
  name: 'whatsapp-queue',
  defaultJobOptions: {
    attempts: 3,
    backoff: { type: 'exponential' as const, delay: 1000 },
  },
};
```

---

### Step 6: Webhook Controller (Inbound)

```typescript
// modules/whatsapp/whatsapp-webhook.controller.ts

// GET /webhook/whatsapp — Meta Verification Challenge
@Get()
@Public()  // MUST bypass JWT auth
verify(
  @Query('hub.mode') mode: string,
  @Query('hub.verify_token') token: string,
  @Query('hub.challenge') challenge: string,
): string {
  if (!this.webhookService.verifyWebhookToken(mode, token)) {
    throw new ForbiddenException('Meta verification check failed');
  }
  return challenge;
}

// POST /webhook/whatsapp — Inbound Message Callback
@Post()
@Public()
@HttpCode(200)  // WhatsApp expects 200, NestJS POST defaults to 201
async callback(
  @Req() req: any,
  @Headers('x-webhook-signature') webhookSignature?: string,
  @Headers('x-hub-signature-256') hubSignature?: string,
): Promise<string> {
  const signature = webhookSignature || hubSignature;
  if (!this.webhookService.verifySignature(req.rawBody, signature)) {
    throw new ForbiddenException('Signature check failed');
  }
  await this.webhookService.enqueueWebhookPayload(req.body);
  return 'EVENT_RECEIVED';
}
```

---

### Step 7: Webhook Service (Signature Verification)

```typescript
// HMAC-SHA256 verification — supports both sha256=<hex> and raw hex formats
verifySignature(rawBody: Buffer | undefined, signatureHeader: string | undefined): boolean {
  if (!this.appSecret) return true;  // Skip in dev when not configured
  if (!rawBody || !signatureHeader) return false;

  let signature = signatureHeader;
  if (signatureHeader.startsWith('sha256=')) {
    signature = signatureHeader.substring(7);
  }

  const hmac = createHmac('sha256', this.appSecret);
  const computed = hmac.update(rawBody).digest('hex');

  const sigBuffer = Buffer.from(signature, 'hex');
  const compBuffer = Buffer.from(computed, 'hex');

  if (sigBuffer.length !== compBuffer.length) return false;
  return timingSafeEqual(sigBuffer, compBuffer);  // Prevents timing attacks
}
```

See `references/parivartanx-payload.md` for the full inbound payload shape and outbound request formats.

---

### Step 8: BullMQ Processor

```typescript
// modules/notifications/whatsapp.processor.ts
@Processor('whatsapp-queue')
@Injectable()
export class WhatsappProcessor extends WorkerHost {
  async process(job: Job<any, any, string>) {
    switch (job.name) {
      case 'process-whatsapp-webhook':
        await this.webhookService.handleWebhookPayload(job.data.payload);
        break;
      case 'send-whatsapp':
        await this.sendWhatsApp(job.data);
        break;
      case 'send-template':
        await this.sendTemplate(job.data);
        break;
    }
  }
}
```

Sanitize template params before sending: `.replace(/[\r\n\t]+/g, ' ').trim()`

---

### Step 9: Event-Driven Integration

```typescript
// Domain service — emits events, never imports WhatsappModule
this.eventEmitter.emit('kyc.approved', { userId, kycRecordId });

// NotificationsListener — bridges domain events to WhatsApp queue
@OnEvent('kyc.approved')
async handleKycApproved(payload: { userId: string; kycRecordId: string }) {
  const notification = await this.notificationsService.create({
    userId: payload.userId,
    type: NotificationType.KYC_APPROVED,
    metadata: {
      templateName: WHATSAPP_TEMPLATES.UTILITY.KYC_APPROVED,
      templateParams: [],
    },
  });
  await this.whatsappQueue.add('send-whatsapp', {
    notificationId: notification._id.toString(),
  });
}
```

---

### Step 10: Raw Body Parsing (Bootstrap)

```typescript
// main.ts — required for HMAC signature verification
const app = await NestFactory.create(AppModule, { rawBody: true });
```

---

## File Structure

```
modules/whatsapp/
├── constants/
│   ├── whatsapp-queue.constant.ts
│   └── whatsapp-templates.constant.ts
├── whatsapp.module.ts
├── whatsapp.service.ts                 # Outbound messaging
├── whatsapp-webhook.controller.ts      # Inbound webhook endpoints
├── whatsapp-webhook.service.ts         # Signature verification & payload processing
└── whatsapp-webhook.service.spec.ts    # Unit tests

modules/notifications/
├── whatsapp.processor.ts              # BullMQ worker
└── notifications.listener.ts          # Event-driven dispatch
```

---

## Common Pitfalls

1. **Missing `@HttpCode(200)` on POST webhook** — NestJS defaults to 201; WhatsApp will retry.
2. **Not enabling raw body parsing** — `req.rawBody` will be undefined; HMAC verification silently fails.
3. **Forgetting `@Public()` on webhook endpoints** — JWT guard will reject all callbacks.
4. **Template parameter count mismatch** — Must exactly match what's registered in Business Manager.
5. **Not sanitizing template params** — Newlines/tabs cause API rejection.
6. **Phone number format** — ParivartanX expects country code prefix (`919876543210`); use `toPhoneNumber()`.

---

## Quick Reference Card

| Component | Responsibility |
|-----------|---------------|
| `WhatsappService` | HTTP calls to ParivartanX API (text, template, OTP) |
| `WhatsappWebhookController` | HTTP endpoints for Meta verification + inbound callbacks |
| `WhatsappWebhookService` | HMAC verification, payload parsing, job enqueuing |
| `WhatsappProcessor` | BullMQ worker — consumes and processes queued jobs |
| `NotificationsListener` | Event subscriber — bridges domain events to WhatsApp queue |
| `WHATSAPP_TEMPLATES` | Constant registry of pre-approved template names |
| `WHATSAPP_QUEUE_CONFIG` | Shared BullMQ queue config (name, retries, backoff) |

---

## Reference Files

| File | Load When |
|------|-----------|
| `references/parivartanx-payload.md` | Parsing inbound webhook payloads / building outbound requests |
| `references/env-template.md` | Setting up environment variables |
| `references/testing-examples.md` | Writing unit tests for webhook service |
