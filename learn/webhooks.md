# Webhooks

Webhooks let your own systems hear about activity in CurrentClient the moment it happens - a new text landing in an inbox, a call wrapping up, a voicemail coming in - instead of you having to poll our API and ask.

## Setting up an endpoint

1. Log into CurrentClient and open **Settings**.
2. Click **Developers** in the left sidebar, then **Webhooks**.
3. Click **Add endpoint**.
4. Give it a **Name** (just for you, so you can tell it apart from any others) and the **Endpoint URL** we should POST to.
5. Pick which events you want to receive - see the full list below.
6. Save it. You'll be shown a **signing secret** once, right after creation - copy it somewhere safe. We use it to sign every delivery so you can confirm it really came from us (more on that in a minute).

This screen only manages `WEBHOOK`-type endpoints - it's separate from the Zapier integration, which handles its own subscriptions.

## Events you can subscribe to

Every delivery is a single `POST` request with a JSON body and a `Content-Type: application/json` header. Here's the full catalog, with an example payload for each.

### `message.received`

Fires when an inbound message lands on one of your routed inboxes.

```json
{
  "id": "MSG-4f9c2a10",
  "phone_number": "+15551234567",
  "sender_name": "Jane Doe",
  "message": "Thanks, see you then!",
  "timestamp": "2026-09-08T14:32:10+00:00",
  "media_urls": []
}
```

`media_urls` is an empty list unless the message included attachments, in which case it's a list of URLs.

### `call.missed`

Fires when an inbound call goes unanswered.

```json
{
  "id": "CALL-7a12e903",
  "phone_number": "+15551234567",
  "caller_name": "Jane Doe",
  "timestamp": "2026-09-08T14:32:10+00:00",
  "duration": "0"
}
```

### `call.completed`

Fires when any call - inbound or outbound, answered or not - finishes.

```json
{
  "id": "CALL-7a12e903",
  "phone_number": "+15551234567",
  "caller_name": "Jane Doe",
  "direction": "inbound",
  "status": "completed",
  "timestamp": "2026-09-08T14:32:10+00:00",
  "duration": "125",
  "note": "",
  "summary": ""
}
```

`note` and `summary` are empty strings when nothing's been added yet.

### `voicemail.received`

Fires when a caller leaves a voicemail.

```json
{
  "id": "CALL-7a12e903",
  "phone_number": "+15551234567",
  "caller_name": "Jane Doe",
  "duration": "42",
  "audio_url": "https://media.currentclient.com/recordings/abc123.mp3",
  "transcription": "Hey, it's Jane, calling to confirm...",
  "timestamp": "2026-09-08T14:32:10+00:00"
}
```

### `callrecording.created`

Fires when a call recording finishes processing and is ready to fetch.

```json
{
  "id": "RE1234567890abcdef1234567890abcdef",
  "call_id": "CALL-7a12e903",
  "phone_number": "+15551234567",
  "caller_name": "Jane Doe",
  "recording_url": "https://media.currentclient.com/recordings/abc123.mp3",
  "duration": "125",
  "timestamp": "2026-09-08T14:32:10+00:00",
  "transcription": "Full call transcript goes here..."
}
```

Timestamps are ISO 8601 in UTC (`+00:00` offset). Every field is always present, even if it's an empty string.

## Verifying a delivery came from us

Every request we send carries two headers:

- `X-CC-Signature` - a hex-encoded HMAC-SHA256 signature
- `X-CC-Timestamp` - the Unix timestamp (seconds) the signature was generated at

To verify a delivery, recompute the signature yourself and compare it to the one we sent - never trust a payload whose signature doesn't match, and never skip this check just because the request came in over HTTPS.

**The recipe:**

1. Read the raw request body exactly as it arrived - don't parse it into JSON and re-serialize it first. Even a harmless-looking change (key order, whitespace) will produce a different signature than the one we computed, and the check will fail even though the payload is genuine.
2. Build the string `"{timestamp}.{raw_body}"` (the timestamp from `X-CC-Timestamp`, a literal period, then the raw body).
3. Compute HMAC-SHA256 of that string, keyed with your endpoint's signing secret, and hex-encode the digest.
4. Compare it to `X-CC-Signature` using a constant-time comparison - a plain `==` leaks timing information an attacker can use to guess the signature byte by byte.
5. We also recommend rejecting anything where `X-CC-Timestamp` is more than a few minutes old (we use 5 minutes on our own inbound webhooks) - that protects you against someone replaying an old, legitimately-signed request.

**Worked example (Python):**

```python
import hashlib
import hmac
import time

WEBHOOK_SIGNING_SECRET = "your-endpoint-secret-here"
TOLERANCE_SECONDS = 300  # 5 minutes


def verify_currentclient_signature(
    raw_body: bytes, timestamp_header: str, signature_header: str
) -> bool:
    """Verify an X-CC-Signature / X-CC-Timestamp pair against raw_body.

    raw_body must be the exact, unparsed request body - read it before
    any JSON deserialization happens.
    """
    try:
        timestamp = int(timestamp_header)
    except (TypeError, ValueError):
        return False

    if abs(int(time.time()) - timestamp) > TOLERANCE_SECONDS:
        return False

    signed_payload = f"{timestamp}.".encode("utf-8") + raw_body
    expected_signature = hmac.new(
        WEBHOOK_SIGNING_SECRET.encode("utf-8"), signed_payload, hashlib.sha256
    ).hexdigest()

    return hmac.compare_digest(expected_signature, signature_header)


# Example use in a Flask-style view:
#
#   raw_body = request.get_data()  # bytes, unparsed
#   ok = verify_currentclient_signature(
#       raw_body,
#       request.headers.get("X-CC-Timestamp", ""),
#       request.headers.get("X-CC-Signature", ""),
#   )
#   if not ok:
#       abort(401)
```

## Retries, delivery logs, and what happens when your endpoint goes quiet

If your endpoint returns anything other than a 2xx status, or doesn't respond at all, we'll retry with exponential backoff: 30 seconds, 1 minute, 2 minutes, 4 minutes, 8 minutes, 16 minutes, 32 minutes, then roughly every hour until that event's schedule runs out.

If three separate events in a row each burn through their entire retry schedule with no successful delivery, we automatically disable the endpoint - that way a broken integration doesn't just fail silently and pile up. When that happens:

- We'll email you explaining what happened.
- You'll get an entry in your Notification Center with the same details.

**Fixing it:** once you've sorted out whatever was wrong at your end, go back to **Settings > Developers > Webhooks**, find the endpoint, and click **Re-enable**. That clears the disabled state and resets the failure count so new events start delivering again right away. One thing it deliberately does *not* do: replay whatever was missed while the endpoint was disabled - if that gap matters to you, reconcile it from your own records, or from our API, once you're back up.

Every attempt - success or failure - lands in that endpoint's delivery log, along with the event, timestamp, and the response we got back, so you can see exactly what went wrong before you need to hit Re-enable.

## Rotating your signing secret

If your secret ever leaks, or you just want to cycle it as good hygiene, you can rotate it from the same endpoint card. Rotating takes effect immediately - the moment you do it, deliveries start signing with the new secret, so update your verification code with the new value right away. Anything you haven't updated will start failing its signature check until you do.
