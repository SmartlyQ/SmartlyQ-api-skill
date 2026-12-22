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

# Errors

> Error codes, response format, and troubleshooting.

## Error response format

All errors follow a consistent JSON structure:

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable description."
  }
}
```

## HTTP status codes

| Code | Meaning |
| - | - |
| `200` | Success |
| `201` | Created |
| `202` | Accepted (async job queued) |
| `204` | No Content (resource deleted) |
| `400` | Bad Request — invalid parameters |
| `401` | Unauthorized — missing or invalid API key |
| `402` | Payment Required — insufficient credits |
| `403` | Forbidden — valid key but insufficient scope |
| `404` | Not Found — resource does not exist |
| `409` | Conflict — duplicate request (idempotency) |
| `422` | Unprocessable Entity - validation error, or a connected platform or provider refused the request (`error.message` carries its reason) |
| `429` | Too Many Requests — rate limited |
| `500` | Internal Server Error |
| `503` | Service Unavailable - a connected platform or one of our services could not be reached, or did not answer in time. The JSON body carries the reason. Retry after a short delay, unless `error.retryable` is `false`: then the change may have been made, and `error.fix` says what to look at first. |

## Common error codes

| Code | Description |
| - | - |
| `UNAUTHORIZED` | API key is missing or invalid |
| `FORBIDDEN` | Key lacks the required scope |
| `NOT_YOUR_POST` | The post exists and this key can see it, but only its author, the workspace owner or an admin may change it (update, delete, unpublish, edit). `error.fix` says what to do. A key acts as the person who created it. |
| `NOT_YOUR_ACCOUNT` | HTTP `403`. The connected account is in this key's workspace and the key can use it (list, read, post to it), but only the workspace owner, an admin or the person who connected it may change it or act through it (rename, pause, resume, disconnect, reconnect, settings, WhatsApp messages, retweets, mention replies). `error.fix` says what to do. A key acts as the person who created it. |
| `ACCOUNT_PERMISSION_MISSING` | In a post's per-account `results` (and its `failures`): the platform refused to publish for that account because its connection is missing a permission, or the account was not picked when it was connected - for example an Instagram account that was not ticked when Facebook asked which accounts to share. Retrying as is fails the same way: reconnect the account, choose **Edit settings** when Facebook asks, tick the account and allow every permission, then retry. |
| `CONNECTION_SCOPE_MISSING` | The connected social account is missing a permission this call needs, usually because it was connected before SmartlyQ requested that permission. Reconnect the account to fix it; `details.reconnect_required` is `true`. |
| `INSUFFICIENT_CREDITS` | Wallet balance too low |
| `SUBSCRIPTION_REQUIRED` | HTTP `403`, `retryable: false`. The account behind the key has no active subscription, so every key, app connection (MCP, Zapier, Make, Pabbly) and webhook of its workspaces is stopped. Checked before rate limiting and billing: a refused call costs nothing, and the API wallet balance is kept for when the subscription is renewed. `details.subscription_state` says why: `ended` ("This account's subscription has been cancelled. Resume your subscription to use the API."), `none` ("This account has no active subscription. Choose a plan to use the API.") or `agency_inactive` ("This workspace is not active. Contact your agency to use the API.", a workspace managed by an agency whose own subscription is over). A subscription cancelled for the end of its billing period keeps working until that day. An unpaid renewal answers `423 BILLING_PAUSED` instead. |
| `RATE_LIMIT_EXCEEDED` | You exceeded your own request limit. See [rate limiting](https://docs.smartlyq.com/guides/rate-limiting.md). |
| `PLATFORM_RATE_LIMITED` | A connected platform is temporarily limiting publishing for that account. Retryable: back off and retry after the cooldown. |
| `SCHEDULE_LIMIT_REACHED` | HTTP `422`, `retryable: false`, from `POST /social/posts`, `POST /social/posts/schedule` and an edit with `PATCH /social/posts/{post_id}` that schedules, moves or re-targets a post. One of the post's accounts would go over its daily posting cap in some 24 hours that include the scheduled time (counting posts scheduled or sent before and after it), so a post would only fail when it is due. Nothing is created. `details.account_id` names the account, `details.limit` the cap. Waiting does not help: schedule it for another day, or delete one of that account's scheduled posts. See [rate limiting](https://docs.smartlyq.com/guides/rate-limiting.md#posting-caps). |
| `AD_ACCOUNT_RATE_LIMITED` | HTTP `429`, `retryable: true`. A change to one ad account has to wait. `error.details.reason` says why: `busy` (another change to that account is still running), `api_change_cap` (30 changes through the API in the last 5 minutes) or `platform_limit` (the ad platform asked us to slow down). Wait `error.details.retry_after` seconds (also the `Retry-After` header), then try once more. `error.details.detail` may add what the call itself said. See [rate limiting](https://docs.smartlyq.com/guides/rate-limiting.md#ad-changes). |
| `LIMIT_REACHED` | You have reached a limit on your account, such as the 200 sub-account cap. Delete what you no longer need, or email [support@smartlyq.com](mailto:support@smartlyq.com) to have it raised. |
| `CONTENT_POLICY_VIOLATION` | The post breaches the [Content Policy](https://smartlyq.com/legal/content-policy) and was not created. Not retryable: edit the content, or contact support if you believe the decision is wrong. |
| `STEP_PERMISSION_DENIED` | HTTP `403` from `POST /automations/{id}/activate`, `/duplicate` and `/versions/{version}/restore`. The person who created the key may not use some steps of that automation (for example deleting contacts, or sending contact details to a webhook or a typed address). Switching on and duplicating check every step; a restore checks every step unless it only changes the wording of message steps. `error.message` names each step and the permission it needs, `details.steps` lists them (`step`, `kind`, `needs`, `needs_label`). Nothing changed: the automation stays as it was. Ask the workspace owner or an admin to give that person the permission, or to do it themselves. |
| `APPROVAL_REQUIRED` | HTTP `403`, `retryable: false`, from `POST /social/posts/{post_id}/edit` and `/update-metadata`, and from `POST /social/posts/schedule` with `recycle`. The workspace needs posts approved, and the person who created the key may not approve posts, so they cannot change a post that is already published or schedule a repeating one. Nothing changed. Use a key created by the workspace owner or by a teammate whose "Approve posts" permission is on. |
| `VALIDATION_ERROR` | Request body failed validation |
| `RESOURCE_NOT_FOUND` | The requested resource does not exist |
| `IDEMPOTENCY_CONFLICT` | A request with this idempotency key was already processed |
| `MODEL_NOT_AVAILABLE` | The requested AI model is not available on your plan |
| `JOB_FAILED` | An async job encountered an error |
| `POST_TYPE_UNSUPPORTED` | `platform_options.<platform>.type` names a post format this platform cannot publish. The message lists the accepted values; see [Platform options](https://docs.smartlyq.com/guides/platform-options.md). |
| `PLATFORM_DAILY_LIMIT_REACHED` | HTTP `422`, not retryable. The platform's daily limit for this post type is used up for a selected account - today, Facebook's 30 Reels per Page in a moving 24-hour window. Nothing is created. Publish after `details.next_available_at`, or send the post as a different type. `details` also carries `account_id`, `limit` and `used`. |
| `COMMUNITY_POSTING_OFF` | HTTP `403` when a post into community channels is created: Communities is not in the plan, the Community app is off in Client hub > Apps, or the platform team switched planner posting off for the workspace. `error.message` says which. See [Community](https://docs.smartlyq.com/platforms/community.md). |
| `COMMUNITY_AUTHOR_NOT_ALLOWED` | HTTP `422` at create or edit, or in a post's per-account `results`: the community post may not appear from that person. Only the workspace owner and admins may set `platform_options.community.post_as_user_id` to someone else, and only to the group's owner, an admin or a moderator - `GET /social/accounts/{account_id}/community/authors` lists who can. |
| `COMMUNITY_CHANNEL_UNAVAILABLE` | HTTP `422` at create or edit, or in `results`: the community channel or its group was deleted, or the group is inactive. `details.account_id` names it. |
| `COMMUNITY_LIMIT_REACHED` | In `results`, not retried automatically: a community limit was reached (posts per channel or group a day, the 15-minute gap, notify-all posts a day). `error.detail` says which and when it frees. Schedule the post later; `GET /social/accounts/{account_id}/community/limits` has the numbers. |
| `COMMUNITY_DUPLICATE_POST` | In `results`, not retried automatically: the same title and text went to that community channel in the last 7 days. Change the title or text. |
| `COMMUNITY_TEMPORARY_ERROR` | In `results`, `retryable: true`: the community could not take the post right now (the author's seat, a file or the save). Retry in a few minutes. |
| `FUNNEL_NOT_FOUND` / `WEBSITE_NOT_FOUND` | HTTP `404`: no funnel or website with that hash in this workspace. `GET /funnels` or `GET /websites` lists them. |
| `STEP_NOT_FOUND` / `PAGE_NOT_FOUND` / `VERSION_NOT_FOUND` / `TEMPLATE_NOT_FOUND` | HTTP `404`: the step, page, version or template id is not part of this funnel, website or workspace. |
| `PAGE_CONVERT_FAILED` | HTTP `422`: the HTML could not be turned into builder elements. `details.reason` is `html_too_large` (over 2 MB), `html_not_markup` (plain text), `html_no_content` (nothing visible in the body) or a bad `url`. |
| `PAGE_FETCH_FAILED` | HTTP `422`: the page at `url` could not be read. Check it opens in a browser without signing in, or send the page as `html`. |
| `BUILDER_LIMIT_REACHED` | HTTP `429`: the plan's monthly number of funnels or websites is used up. `details` has `feature`, `limit` and `usage`. |
| `BUILDER_API_RATE_LIMITED` | HTTP `429`, `retryable: true`: the workspace reached 60 page changes an hour, or 20 page copies from a `url` a day, through the API. Wait, or make the change in the builder. |
| `PREVIEW_NOT_REVIEWED` | HTTP `403` from a funnel's preview page (not the API): a form sign-up or checkout on a funnel changed through the API that nobody has opened in the app yet. Open it in the builder, then try the preview again. |
| `PLATFORM_ERROR` | HTTP `422`. The connected platform refused the request, for example an expired token or a value it does not accept. `error.message` includes the platform's own reason. Fix the request or reconnect the account; retrying the same request will fail the same way. |
| `PLATFORM_UPSTREAM_ERROR` | HTTP `422` from the WhatsApp endpoints: WhatsApp refused the request, with its reason in `error.message`. HTTP `503` only when WhatsApp could not be reached. |
| `PROVIDER_ERROR` | HTTP `422`. An AI or media provider could not produce a result. When `retryable` is `true`, the same request can succeed on a second try. |

## Idempotency

For POST requests, include an `X-Idempotency-Key` header to prevent duplicate operations:

```bash
curl -X POST https://api.smartlyq.com/v1/articles/generate \
  -H "Authorization: Bearer sqk_live_xxxxxxxxxxxx" \
  -H "X-Idempotency-Key: unique-request-id-123" \
  -H "Content-Type: application/json" \
  -d '{ "topic": "My Article", "language": "en" }'
```

Idempotency keys expire after **24 hours**.

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
