# Testing Examples

Unit tests for the WhatsApp integration using **Jest** with the **AAA (Arrange-Act-Assert)** pattern.

---

## Mock Setup

```typescript
import { ConfigService } from '@nestjs/config';
import { WhatsappWebhookService } from './whatsapp-webhook.service';
import { WhatsappService } from './whatsapp.service';
import { createHmac } from 'crypto';

describe('WhatsappWebhookService', () => {
  let service: WhatsappWebhookService;
  let mockConfig: ConfigService;
  let mockDomainService: any;  // Replace with your domain service (NewsService, OrderService, etc.)
  let mockWhatsappService: WhatsappService;
  let mockQueue: any;

  const appSecret = 'my-webhook-secret-key-123456';
  const verifyToken = 'my-verify-token-key-abc';

  beforeEach(() => {
    // [AAA] Arrange — shared mocks
    mockConfig = {
      get: jest.fn((key: string) => {
        if (key === 'whatsapp.webhookVerifyToken') return verifyToken;
        if (key === 'whatsapp.webhookSecret') return appSecret;
        return null;
      }),
    } as any;

    mockDomainService = {
      findByWamid: jest.fn(),
      findByTitle: jest.fn(),
      updateStatus: jest.fn(),
    } as any;

    mockWhatsappService = {
      sendText: jest.fn(),
      sendTemplate: jest.fn(),
    } as any;

    mockQueue = {
      add: jest.fn(),
    };

    service = new WhatsappWebhookService(
      mockConfig,
      mockDomainService,
      mockWhatsappService,
      mockQueue,
    );
  });
```

---

## Webhook Token Verification

```typescript
  it('should_verify_meta_webhook_challenge_token_successfully', () => {
    // [AAA] Act & Assert
    expect(service.verifyWebhookToken('subscribe', verifyToken)).toBe(true);
    expect(service.verifyWebhookToken('subscribe', 'wrong-token')).toBe(false);
    expect(service.verifyWebhookToken('wrong-mode', verifyToken)).toBe(false);
  });
```

---

## HMAC Signature Verification

```typescript
  it('should_verify_payload_signature_successfully_when_matched', () => {
    // [AAA] Arrange
    const body = Buffer.from(JSON.stringify({ event: 'test' }));
    const signature = createHmac('sha256', appSecret)
      .update(body)
      .digest('hex');
    const header = `sha256=${signature}`;

    // [AAA] Act
    const isValid = service.verifySignature(body, header);

    // [AAA] Assert
    expect(isValid).toBe(true);
  });

  it('should_verify_raw_hex_signature_without_prefix_successfully', () => {
    // [AAA] Arrange
    const body = Buffer.from(JSON.stringify({ event: 'test' }));
    const signature = createHmac('sha256', appSecret)
      .update(body)
      .digest('hex');

    // [AAA] Act — no 'sha256=' prefix (ParivartanX format)
    const isValid = service.verifySignature(body, signature);

    // [AAA] Assert
    expect(isValid).toBe(true);
  });

  it('should_fail_signature_verification_when_header_mismatched', () => {
    // [AAA] Arrange
    const body = Buffer.from(JSON.stringify({ event: 'test' }));
    const header = 'sha256=invalid-signature';

    // [AAA] Act
    const isValid = service.verifySignature(body, header);

    // [AAA] Assert
    expect(isValid).toBe(false);
  });
```

---

## Queue Enqueuing

```typescript
  it('should_enqueue_webhook_payload_successfully', async () => {
    // [AAA] Arrange
    const payload = { event: 'test' };

    // [AAA] Act
    await service.enqueueWebhookPayload(payload);

    // [AAA] Assert
    expect(mockQueue.add).toHaveBeenCalledWith('process-whatsapp-webhook', {
      payload,
    });
  });
```

---

## Payload Processing (ParivartanX Format)

```typescript
  it('should_process_parivartanx_approve_payload_correctly', async () => {
    // [AAA] Arrange
    const entityId = '64abc123def4567890abcdef';
    const originalMessageId = 'ea9a9c64-1034-45d5-981b-e9ff46d48359';
    const adminPhone = '919060924752';

    const parivartanPayload = {
      event: 'message.received',
      data: {
        message: {
          id: 'aa192761-28fe-48f0-ab1c-8dd32d58c96d',
          body: 'Approve',
          senderNumber: adminPhone,
          replyToMessageId: originalMessageId,
        },
      },
    };

    mockDomainService.findByWamid = jest.fn().mockResolvedValue({
      _id: entityId,
      title: 'Test Entity',
      wamid: originalMessageId,
    });

    // [AAA] Act
    await service.handleWebhookPayload(parivartanPayload);

    // [AAA] Assert
    expect(mockDomainService.findByWamid).toHaveBeenCalledWith(originalMessageId);
    expect(mockDomainService.updateStatus).toHaveBeenCalledWith(
      entityId,
      'PUBLISHED',  // Replace with your status enum
    );
    expect(mockWhatsappService.sendText).toHaveBeenCalledWith(
      adminPhone,
      expect.stringContaining('Published'),
    );
  });

  it('should_process_parivartanx_reject_payload_correctly', async () => {
    // [AAA] Arrange
    const entityId = '64abc123def4567890abcdef';
    const originalMessageId = 'ea9a9c64-1034-45d5-981b-e9ff46d48359';
    const adminPhone = '919060924752';

    const parivartanPayload = {
      event: 'message.received',
      data: {
        message: {
          id: 'aa192761-28fe-48f0-ab1c-8dd32d58c96d',
          body: 'Reject',
          senderNumber: adminPhone,
          replyToMessageId: originalMessageId,
        },
      },
    };

    mockDomainService.findByWamid = jest.fn().mockResolvedValue({
      _id: entityId,
      title: 'Test Entity',
      wamid: originalMessageId,
    });

    // [AAA] Act
    await service.handleWebhookPayload(parivartanPayload);

    // [AAA] Assert
    expect(mockDomainService.findByWamid).toHaveBeenCalledWith(originalMessageId);
    expect(mockDomainService.updateStatus).toHaveBeenCalledWith(
      entityId,
      'HIDDEN',  // Replace with your status enum
    );
  });
```

---

## Title Extraction Fallback

```typescript
  it('should_parse_article_title_from_quoted_body_and_use_for_lookup', async () => {
    // [AAA] Arrange
    const entityId = '64abc123def4567890abcdef';
    const adminPhone = '919060924752';
    const originalTitle = 'Company (Co.) $1B Funding';

    const parivartanPayload = {
      event: 'message.received',
      data: {
        message: {
          id: 'aa192761-28fe-48f0-ab1c-8dd32d58c96d',
          body: 'Approve',
          senderNumber: adminPhone,
          replyToMessageId: 'some-uuid-not-wamid',
          quotedBody: `📰 *New Article for Review*\n\n*Title:* ${originalTitle}\n\n*Source:* example.com`,
        },
      },
    };

    mockDomainService.findByTitle = jest.fn().mockResolvedValue({
      _id: entityId,
      title: originalTitle,
    });

    // [AAA] Act
    await service.handleWebhookPayload(parivartanPayload);

    // [AAA] Assert
    expect(mockDomainService.findByTitle).toHaveBeenCalledWith(originalTitle);
    expect(mockDomainService.updateStatus).toHaveBeenCalledWith(
      entityId,
      'PUBLISHED',
    );
  });

  it('should_fallback_to_wamid_if_title_lookup_returns_null', async () => {
    // [AAA] Arrange
    const entityId = '64abc123def4567890abcdef';
    const originalMessageId = 'ea9a9c64-1034-45d5-981b-e9ff46d48359';
    const adminPhone = '919060924752';

    const parivartanPayload = {
      event: 'message.received',
      data: {
        message: {
          id: 'aa192761-28fe-48f0-ab1c-8dd32d58c96d',
          body: 'Approve',
          senderNumber: adminPhone,
          replyToMessageId: originalMessageId,
          quotedBody: '*Title:* Nonexistent Title\n\n*Source:* example.com',
        },
      },
    };

    mockDomainService.findByTitle = jest.fn().mockResolvedValue(null);
    mockDomainService.findByWamid = jest.fn().mockResolvedValue({
      _id: entityId,
      title: 'Fallback title',
      wamid: originalMessageId,
    });

    // [AAA] Act
    await service.handleWebhookPayload(parivartanPayload);

    // [AAA] Assert
    expect(mockDomainService.findByTitle).toHaveBeenCalled();
    expect(mockDomainService.findByWamid).toHaveBeenCalledWith(originalMessageId);
    expect(mockDomainService.updateStatus).toHaveBeenCalledWith(
      entityId,
      'PUBLISHED',
    );
  });
});
```

---

## Test Coverage Checklist

When writing tests for your WhatsApp integration, ensure you cover:

- [ ] Webhook token verification (valid token, wrong token, wrong mode)
- [ ] HMAC signature verification (valid match, invalid match, missing body, missing header)
- [ ] Raw hex format (no `sha256=` prefix) — ParivartanX-specific
- [ ] Queue enqueuing (job name and data shape)
- [ ] Approve action → entity published
- [ ] Reject action → entity hidden
- [ ] Title extraction from `quotedBody` (happy path)
- [ ] Fallback to `wamid` when title not found
- [ ] Special characters in title (parentheses, brackets, dollar signs)
- [ ] Missing message / no reply context → graceful skip
