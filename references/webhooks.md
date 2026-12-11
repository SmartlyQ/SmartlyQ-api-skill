<!-- Mirrored from https://docs.smartlyq.com. The docs are the source of truth;
     if this file and the docs disagree, the docs win. -->

---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.smartlyq.com/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.smartlyq.com/llms.txt
> Use this file to discover all available pages before exploring further.

# Webhooks

> Receive real-time notifications when events happen.

## Overview

Webhooks let your server receive HTTP POST callbacks when events occur in SmartlyQ - a post publishing, a new comment or DM arriving, a contact being created, your wallet running low, and more. Events cover posting, accounts, inbox, reviews, jobs, billing, commerce, CRM and calendar.

## Setting up webhooks

Two ways to register an endpoint (both HTTPS-only, public URLs):

* **Dashboard**: [Developer Dashboard](https://app.smartlyq.com/next/developer) → **Webhooks** tab → add an endpoint URL and select events.
* **API**: `POST /webhooks` with `url` and an `events` array (see the [API reference](https://docs.smartlyq.com/api-reference/webhooks/create-webhook.md)). The response includes the signing `secret` - shown exactly once. A connected app (Zapier, Pabbly Connect, Make) gets no secret, and when it subscribes an address it already has, that webhook is updated instead of a second one being added.

The full management surface via API: list (`GET /webhooks`), create (`POST /webhooks`), update url/events or pause/resume (`PUT /webhooks/{id}`), send a signed test delivery (`POST /webhooks/{id}/test`), inspect the delivery log (`GET /webhooks/logs`), and delete (`DELETE /webhooks/{id}`).

Limits and safety: up to **10 active webhooks per workspace** that you add yourself (dashboard or API key), plus up to **50** created by connected apps such as Zapier, Pabbly Connect and Make (one per Zap, workflow or scenario, removed by the app when the trigger is turned off); paused and failing webhooks do not count; URLs must be public HTTPS endpoints (internal/private addresses are rejected at save time and re-checked at delivery time); unknown event names are rejected with a validation error. Webhooks are a developer-workspace resource: the `X-Profile-Id` header is not accepted on webhook routes - profile events reach your webhooks automatically via fan-up.

> [!TIP]
>
> `POST /webhooks/{id}/test` sends a `webhook.test` event through the real signing pipeline (same headers, same HMAC) and returns the outcome synchronously - the fastest way to verify your endpoint and signature code. Test deliveries are never retried.

## Delivery envelope

Every delivery is JSON with the same envelope:

```json
{
  "id": "evt_9f2c1a7d3b4e5f60718293a4",
  "event": "post.published",
  "created_at": "2026-07-26T14:30:00Z",
  "data": {
    "post_id": 12345,
    "status": "published",
    "platforms": [
      { "platform": "instagram", "success": true },
      { "platform": "twitter", "success": true }
    ],
    "results": [
      { "platform": "instagram", "account": "acmecoffee", "account_id": 750, "account_username": "acmecoffee", "status": "success",
        "platform_post_id": "18122306330050894", "url": "https://www.instagram.com/p/DfmBzzwEq9x/", "published_at": "2026-07-26T14:29:58Z", "error": null },
      { "platform": "twitter", "account": "Acme Coffee", "account_id": 771, "account_username": "acmecoffee", "status": "success",
        "platform_post_id": "1817234567890123456", "url": "https://x.com/acmecoffee/status/1817234567890123456", "published_at": "2026-07-26T14:29:59Z", "error": null }
    ]
  }
}
```

* `id` is a **stable event identifier**: it is shared across fan-out to multiple endpoints and reused on every retry of the same delivery, so you can deduplicate at-least-once delivery. It is also echoed in the `X-SmartlyQ-Event-Id` header so you can dedupe without parsing the body.
* `created_at` is UTC, ISO 8601.
* `data` is the event-specific payload (catalog below).

> [!NOTE]
>
> **Profiles fan-up:** if you use [Profiles](https://docs.smartlyq.com/guides/profiles.md) (sub-accounts for your end customers), events raised inside a profile's workspace are also delivered to **your** webhooks, with two extra fields added to `data`: `profile_id` and `profile_workspace_id`, so you can attribute the event to the right end customer.

## Headers

| Header | Value |
| - | - |
| `Content-Type` | `application/json` |
| `X-SmartlyQ-Signature` | `t=<timestamp>,v1=<hmac>` (see below) |
| `X-SmartlyQ-Event` | The event name, e.g. `post.published` |
| `X-SmartlyQ-Event-Id` | The envelope's stable `id`, for deduplication |
| `User-Agent` | `SmartlyQ-Webhook/1.0` |

## Verifying signatures

`X-SmartlyQ-Signature` carries `t=<timestamp>,v1=<hmac>`, where `<hmac>` is the HMAC-SHA256 of `<timestamp>.<raw-body>` keyed with your webhook secret. The timestamp rotates on every attempt; the body (and `id`) stay the same.

```javascript
const crypto = require("crypto");

// rawBody = the exact bytes of the request body (do not re-serialize the JSON)
function verifySignature(rawBody, signatureHeader, secret) {
  const parts = Object.fromEntries(
    signatureHeader.split(",").map((kv) => kv.split("="))
  );
  const expected = crypto
    .createHmac("sha256", secret)
    .update(`${parts.t}.${rawBody}`)
    .digest("hex");
  return crypto.timingSafeEqual(
    Buffer.from(parts.v1),
    Buffer.from(expected)
  );
}
```

> [!WARNING]
>
> Always verify the signature before processing a webhook. Unverified payloads may be spoofed. The signing secret is shown once, when you create the endpoint.

## Retry policy

* Non-2xx responses are retried up to **5 attempts** with exponential backoff (the first at once, then ≈2, 4, 8 and 16 minutes later).
* If your endpoint answers `429` with a `Retry-After` header, we honor it (capped at 1 hour) instead of the standard backoff.
* After the final attempt the delivery is marked **dead-letter** (it is not silently dropped - you can re-run it from the dashboard Logs).
* **10 consecutive failures** flip the endpoint to `failing` and pause deliveries until you fix and re-enable it.
* A `410 Gone` answer is never retried: it means the receiver no longer wants the events. A webhook a connected app created is deleted; one you added is set to `failing`.
* Delivery records are retained for **90 days**.

## Event catalog

All registerable events. Registering an event name outside this catalog is rejected with a validation error.

### Posting

| Event | Fires when | `data` fields |
| - | - | - |
| `post.published` | Every platform target published | `post_id`, `status`, `platforms[]` (`platform`, `success`; on failures `error` `{code, message, retryable}` plus, when the failure came from SmartlyQ's own pre-publish checks, `error.detail` with the exact human-readable reason, e.g. `"Twitter/X caption is 312 characters; the limit is 280. Trim 32 characters and retry."`; when media was auto-fixed before publishing, `transcoded[]` lists what was converted, e.g. `"Video was vp9/webm; converted to H.264/AAC MP4."`); `results[]`, one entry per social account with its own link, platform post id and worded error (the `PostResult` shape in the API reference: `platform`, `account`, `account_id`, `account_username`, `status`, `platform_post_id`, `url`, `published_at`, `error`) |
| `post.partial` | Some platforms published, some failed | same as `post.published` |
| `post.failed` | Every platform target failed | same as `post.published` |
| `post.scheduled` | A post was accepted and queued for a future publish | `post_id`, `status`, `scheduled_at`, `platforms[]` |
| `post.cancelled` | A scheduled post was cancelled before publishing | `post_id`, `status` |
| `post.recycled` | A recycling chain spawned a new occurrence of a post | `post_id` (the new occurrence), `recycled_from`, `status`, `scheduled_at` |
| `post.external.created` | A post authored natively on the platform (not via SmartlyQ) was detected by external sync | `post_id`, `platform`, `remote_id`, `status` (`external`) |
| `post.external.updated` | A synced native post's text or media changed on the platform | same as `post.external.created` |

`post.published`, `post.partial` and `post.failed` describe the post's overall state: `platforms[]` and `results[]` always cover the whole post.

* **After a retry** (from the API, the app's Retry button or the automatic retry) one of them is sent again **only when the post's state changed**, for example `post.failed` and later `post.published`. `retried[]` then lists the platforms that were tried again. A retry that leaves the state as it was sends nothing, so a post that keeps failing does not run your workflow on every attempt. One exception: when the automatic retry gives up, a last `post.failed` or `post.partial` is sent with `will_retry: false`.
* **`will_retry`** (on all three events): `true` when the automatic retry will try the post again (at most 3 attempts, within 24 hours), so you can wait for the final outcome; `false` when it will not, for example after 3 attempts or when every failure needs you to change something. Always `false` on `post.published`, so one filter "will\_retry is false" catches every finished post.
* They are also sent when a post fails as a whole outside a publish run, for example it was stuck mid-publish, or the social service is not enabled for the workspace.
* In webhooks, `results[].error.fix` and `results[].error.docs_url` are always `null`; `code`, `message`, `retryable` and `detail` are the same as on the API. API answers also fill in `fix`; `docs_url` is filled in only where an error reference page is published, so expect `null`.
* One post can produce more than one of these events: deduplicate on the envelope `id`, not on `post_id`.

### Accounts

| Event | Fires when | `data` fields |
| - | - | - |
| `account.connected` | A social account is connected or reactivated | `account_id`, `platform`, `account_name`, `account_username` |
| `account.disconnected` | An account's connection was revoked/invalidated | `account_id`, `platform`, `account_name`, `reason` |
| `account.token_expired` | An account's token expired (reconnect to resume) | `account_id`, `platform`, `account_name`, `reason` |

### Inbox

| Event | Fires when | `data` fields |
| - | - | - |
| `comment.received` | A new comment is ingested on one of your posts | `platform`, `account_id`, `social_post_id` (null for external posts), `remote_post_id`, `remote_comment_id`, `author_name`, `content`, `is_reply`, `commented_at` |
| `message.received` | A new incoming DM is ingested | `platform`, `account_name`, `conversation_id`, `message_id`, `remote_message_id`, `sender_name`, `content`, `sent_at` |
| `message.sent` | An outbound DM was delivered from the inbox (via app or API) | `platform`, `conversation_id`, `message_id`, `remote_message_id`, `content` |
| `conversation.started` | A new inbox conversation was opened with a contact | `platform`, `conversation_id`, `participant_name` |
| `reaction.received` | A participant added or removed an emoji reaction on a message | `platform`, `action` (`added`/`removed`), `emoji`, `conversation_id`, `message_id`, `remote_message_id` |
| `message.delivered` | An outbound message reached the recipient (WhatsApp) | `platform`, `remote_message_id`, `status` |
| `message.read` | The recipient opened an outbound message (WhatsApp) | `platform`, `remote_message_id`, `status` |
| `message.failed` | An outbound message failed to deliver (WhatsApp) | `platform`, `remote_message_id`, `status`, `error` `{code, title, message}` |

### Reviews

| Event | Fires when | `data` fields |
| - | - | - |
| `review.new` | A new review was posted on a connected account (Google Business) | `review_id`, `account_id`, `platform`, `rating`, `author_name`, `content`, `created_at` |
| `review.updated` | A review was edited, or you posted/removed a reply | same as `review.new`, plus `reply` when present |

### Jobs

| Event | Fires when | `data` fields |
| - | - | - |
| `job.completed` | An async job finished successfully | `job_id`, `type`, `status`; for `type: "shorts"` also `job_uid`, `clip_count`, `clips[]` (same shape as `GET /shorts/{uid}`); for `type: "edit"` also `stage` (`ready` with `editor_url`, or `exported` with `output_url`) and `duration_ms` |
| `job.failed` | An async job failed | `job_id`, `type`, `status`, `error` |

#### Per-job webhook URL

`POST /shorts/generate` and `POST /edits` also take a `webhook_url`: a public HTTPS URL that gets this job's `job.completed` or `job.failed`, even if you have no registered webhooks. The 202 response returns a `webhook_secret` for that job, shown once; verify `X-SmartlyQ-Signature` on those deliveries with it. Same envelope, retries and safety checks as registered webhooks. A Magic Shorts job whose clips all failed is reported as `job.failed`.

A video edit (`POST /edits`) sends `job.completed` twice: when it is ready (`stage: "ready"`, open it with `editor_url`) and when an export finishes (`stage: "exported"`, the MP4 at `output_url`). A failure sends `job.failed` with `stage` `edit` or `export`, `error` and `error_code`. Each is sent once per edit or export.

### Billing & keys

| Event | Fires when | `data` fields |
| - | - | - |
| `balance.low` | Wallet balance crossed below the low threshold | `balance`, `threshold` |
| `balance.depleted` | Wallet balance reached zero | `balance` |
| `key.revoked` | An API key was revoked | `key_id`, `key_prefix`, `name` |
| `wallet.recharge.succeeded` | Auto-recharge charged your card and credited the wallet | `amount`, `currency`, `balance_after` |
| `wallet.recharge.failed` | Auto-recharge failed (or grace expired) | `amount`, `currency`, `error`, `balance`, `retry_after`; on grace-expiry pauses instead: `reason`, `profiles_paused`, `grace_days` |
| `account_billing.charged` | Monthly per-account billing charged your wallet | `period`, `accounts`, `amount`, `balance_after` |
| `account_billing.failed` | Monthly per-account billing could not charge | `period`, `accounts`, `amount_due`, `error`, `grace_days_remaining`; after grace: `profiles_paused` |

### Commerce

Payments your customers make to you: orders from your funnels, stores, payment links and invoices, form payments, and SaaS packages your clients buy; and invoices that are not paid by their due date.

| Event | Fires when | `data` fields |
| - | - | - |
| `order.paid` | An order was paid (once per order), a form took a payment, or a client bought a SaaS package (sent to the agency's workspace) | `email`, `contact` (as in CRM events, when the order is linked to one), `payment` `{order_id, amount, currency, email, name, source, test, subscription}`; a form payment has `payment_intent` instead of `order_id`, plus `form` `{id, submission_id, name}` and `fields`; a SaaS package sale has `order_id` 0, `source` `saas_package`, `package_id`, `package_name` and `client_workspace_id` (no `test` or `subscription`) |
| `order.payment_failed` | A checkout was declined, or a subscription renewal charge failed | `email`, `contact` (when linked), `payment` `{order_id, amount, currency, email, name, source, reason}` with `reason` `declined` or `rebill_failed` |
| `subscription.canceled` | A subscription ended: cancelled at once, or at the end of the period it was set to cancel at; also when a client's SaaS package subscription ends (sent to the agency's workspace) | `email`, `contact` (when linked), `subscription` `{order_id, subscription_id, email, name, source}`; a SaaS package adds `package_id`, `package_name` and `client_workspace_id`, with `order_id` 0 |
| `invoice.overdue` | An invoice you sent reached its due date and is still unpaid (sent or viewed). Checked every hour: it goes out on the day the invoice falls due, and invoices that fell due in the 7 days before are caught up (for example right after you subscribe), older ones are not. With an Invoice overdue automation in the workspace it can also go out with that automation's run. Sent once per invoice; invoices with no customer email are skipped | `email` (the contact's, or the invoice's customer email when there is no contact), `contact` (when linked), `invoice` `{invoice_id, number, amount, currency, email, name, due_date}` with `due_date` as `YYYY-MM-DD` |

`amount` is in major units (e.g. `49.5`). These events carry customer details, so a webhook created by a team member without access to payments, or limited to the contacts assigned to them, does not receive them.

### CRM

CRM events fire regardless of whether the change came from the app or the API.

| Event | Fires when | `data` fields |
| - | - | - |
| `contact.created` | A contact is created | `email`, `contact` `{id, email, name, first_name, last_name, company, phone, tags[], attributes{}}` |
| `contact.updated` | A contact is updated | same as `contact.created` |
| `contact.tag_added` | A tag is added to a contact | same as `contact.created`, plus `tag` |
| `contact.tag_removed` | A tag is removed from a contact | same as `contact.created`, plus `tag` |
| `deal.created` | An opportunity is created | `email`, `deal` `{id, name, email, value, stage, status, pipeline_id, assigned_user_id, stage_changed_at}` |
| `deal.stage_changed` | An opportunity moved stage | same as `deal.created`, plus `deal.old_stage` |
| `deal.won` | An opportunity was marked won | same as `deal.created` |
| `deal.lost` | An opportunity was marked lost | same as `deal.created` |

### Calendar

Booking events fire once per real change to a booking made through your event types - from the booking page, the app, the API or the calendar itself. A repeated update that changes nothing sends nothing.

| Event | Fires when | `data` fields |
| - | - | - |
| `booking.created` | Someone booked a time that needs no approval | `email`, `contact` (as in CRM events), `booking` (below) |
| `booking.requested` | Someone booked a time that needs the host's approval; `booking.confirmed` or `booking.rejected` follows | same as `booking.created` |
| `booking.confirmed` | The host accepted a booking that was waiting | same as `booking.created` |
| `booking.rescheduled` | A booking moved to another time - by the host, or by the guest after the host asked them to pick a new time (sent once the new time is booked) | same as `booking.created`; `booking.uid` is the new uid, `booking.rescheduled_from_uid` the previous one |
| `booking.cancelled` | A booking was cancelled, by the guest or the host | same as `booking.created`, plus `booking.cancellation_reason` when one was given |
| `booking.rejected` | The host turned down a booking that was waiting | same as `booking.cancelled` |
| `booking.no_show` | A booking was marked as a no-show | same as `booking.created` |
| `booking.no_show_updated` | Who did not come changed: a guest was marked or unmarked as not coming, or a no-show was undone | same as `booking.created`; `booking.no_show_guests` lists who did not come, empty when nobody |
| `booking.completed` | A booking was marked as completed | same as `booking.created` |
| `booking.paid` | A payment for a booking went through - the deposit, or a later charge such as a no-show fee | same as `booking.created`, plus `booking.payment` `{amount_minor, currency, payment_intent, test_mode}` (`amount_minor` in the currency's smallest unit, e.g. cents) |
| `booking.started` | A confirmed booking's start time arrived | same as `booking.created`; sent within about a minute of the start |
| `booking.ended` | A booking's end time passed (not for cancelled or moved bookings) | same as `booking.created`; sent within about a minute of the end |

`booking` is `{id, uid, status, title, description, start_time, end_time, timezone, location {type, meeting_url, address}, event_type {id, slug, title}, host {name, email, user_id}, guests[], no_show_guests[], topic, guest_notes, answers{}, is_recurring, rescheduled_from_uid, created_at}`. `start_time` and `end_time` are UTC (ISO 8601); `timezone` is the guest's. `topic` is the answer to the built-in question "What is this meeting about?", `guest_notes` what the guest wrote in the form's notes field, and `answers` the booker's answers to the questions you added, keyed by question name. `no_show_guests` are the emails of the guests marked as not coming (lower-case, empty when nobody). Your team's own booking notes are never included.

Booking events carry contact details, so they follow the same rule as CRM events: a webhook created by a team member without CRM access, or limited to the contacts assigned to them, does not receive them. Appointments copied in from a connected Google Calendar are not bookings and send no booking events.

> [!NOTE]
>
> Machine-readable payload schemas for every event ship in the [OpenAPI spec](https://docs.smartlyq.com/openapi.json) under the standard OpenAPI 3.1 `webhooks` object, so SDK generators and AI agents can consume them.

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
