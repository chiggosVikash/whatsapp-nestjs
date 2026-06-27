# ParivartanX Webhook Payload Shapes

## Inbound Message (Reply to Template)

When a user replies to a template message (e.g., taps a button or sends a text reply):

```json
{
  "event": "message.received",
  "data": {
    "message": {
      "id": "aa192761-28fe-48f0-ab1c-8dd32d58c96d",
      "body": "Approve",
      "senderNumber": "919876543210",
      "replyToMessageId": "ea9a9c64-1034-45d5-981b-e9ff46d48359",
      "quotedBody": "📰 *New Article for Review*\n\n*Title:* Example Article Title\n\n*Source:* example.com\n\n*Summary:* Article summary text here...",
      "footerButtonText": "Approve"
    }
  }
}
```

### Field Reference

| Field | Type | Description |
|-------|------|-------------|
| `event` | `string` | Always `"message.received"` for inbound messages |
| `data.message.id` | `string` (UUID) | Unique ID of this inbound message |
| `data.message.body` | `string` | The text content of the reply |
| `data.message.senderNumber` | `string` | Sender's phone number with country code (e.g., `919876543210`) |
| `data.message.replyToMessageId` | `string` (UUID) | ID of the original outbound message being replied to — use this to correlate with the entity that triggered the outbound message |
| `data.message.quotedBody` | `string` (optional) | Full text of the original outbound message — useful for title extraction when `replyToMessageId` correlation fails |
| `data.message.footerButtonText` | `string` (optional) | Text of the tapped footer button (if the reply was a button tap) |

---

## Outbound Message Response (Send Template)

When you call `POST /api/project/v1/messages/send-template`, ParivartanX returns:

```json
{
  "messageId": "ea9a9c64-1034-45d5-981b-e9ff46d48359",
  "status": "sent",
  "timestamp": "2025-01-15T10:30:00.000Z"
}
```

### Message ID Extraction

The response may return the message ID in different fields depending on the endpoint version:

```typescript
const wamid =
  response?.messageId ||
  response?.msgId ||
  response?.id ||
  response?.data?.messageId ||
  response?.data?.id;
```

> **Important:** Store the extracted `wamid` (WhatsApp Message ID) against the entity that triggered the outbound message. This is how you correlate inbound replies back to the original entity.

---

## Outbound Text Message Payload

**Endpoint:** `POST /api/project/v1/messages`

```json
{
  "sessionId": "your-session-id",
  "to": "919876543210",
  "type": "text",
  "text": {
    "body": "Your message text here"
  }
}
```

---

## Outbound Template Message Payload

**Endpoint:** `POST /api/project/v1/messages/send-template`

```json
{
  "sessionId": "your-session-id",
  "to": "919876543210",
  "templateName": "article_review_v1",
  "languageCode": "en",
  "templateParams": ["Param 1", "Param 2", "Param 3"],
  "headerImageUrl": "https://example.com/image.jpg"
}
```

### Template Parameter Rules

- Parameters are positional — order matters
- Must match the exact count registered in WhatsApp Business Manager
- Sanitize before sending: `.replace(/[\r\n\t]+/g, ' ').trim()`
- `headerImageUrl` is optional — only include if the template has a header image component

---

## Webhook Signature Headers

ParivartanX sends the HMAC-SHA256 signature in one of two headers:

| Header | Format | Example |
|--------|--------|---------|
| `x-webhook-signature` | Raw hex | `a1b2c3d4e5f6...` |
| `x-hub-signature-256` | Prefixed hex | `sha256=a1b2c3d4e5f6...` |

Your verification code should handle both:

```typescript
const signature = webhookSignature || hubSignature;
// Then strip 'sha256=' prefix if present before HMAC comparison
```
