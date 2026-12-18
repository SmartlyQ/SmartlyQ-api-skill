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

# Rate Limiting

> API request limits, posting caps, and how to handle them.

There are two independent limits. **Request limits** govern how often you may call the API. **Posting caps** govern how often a single connected account may publish. A request can pass the first and still be refused by the second.

## Request limits

Your allowance belongs to your workspace and scales with the number of social accounts its owner has connected, because that is what determines how much work your integration legitimately has to do.

| Connected accounts | Requests per minute | Analytics requests per second |
| - | - | - |
| 0 to 2 | 60 | 6 |
| 3 to 2,000 | 600 | 10 |
| 2,001 and more | 1,200 | 20 |

The limit moves as soon as you connect or disconnect an account. There is no separate request limit per platform.

**All API keys in a workspace share this one allowance**, including the keys that MCP connections create, so adding keys does not add requests. Test keys (`sqk_test_`) have a separate allowance of the same size, so sandbox traffic never uses up your live one.

### The analytics burst limit

The analytics endpoints carry an additional per-second ceiling: your per-minute allowance divided by 60, never below 6. It applies to every endpoint requiring the `analytics:read` scope.

This exists so a dashboard refresh cannot spend a whole minute's budget in one burst and then stall. If you hit it, you receive a 429 with `Retry-After: 1`. The rejected request does **not** count against your per-minute allowance.

Every other endpoint is governed by the per-minute window alone.

> [!NOTE]
>
> If your key has a custom rate limit configured, that value is used instead of the table above, and that key has an allowance of its own.

## Posting caps

Each connected account has its own publishing cap for any 24 hours, whoever posts to it. The caps are per account, so connecting more accounts raises your total throughput; they are not a shared pool, and there is no limit across accounts.

| Platform | Posts in any 24 hours, per account |
| - | - |
| Threads | 250 |
| Instagram | 100 |
| Facebook | 100 |
| X | 50 |
| Pinterest | 25 |
| TikTok | 15 |
| YouTube | 10 |
| Every other platform | 50 |

TikTok counts video and photo posts together, and TikTok's own limit of about 15 a day is shared with every other app the account posts through.

On top of the daily cap, **every account is limited to 25 posts per hour** across all platforms, so a day's allowance cannot be published in a single burst.

When an account is capped, publishing to it is refused before the platform is called, and the response tells you which limit was reached and when to retry. If you publish to several accounts at once, the accounts still under their caps go through; only the capped ones are held back.

Scheduling checks the daily cap too: a post is refused with `422 SCHEDULE_LIMIT_REACHED` when one of its accounts would go over its daily cap in any 24 hours that include the scheduled time, counting the posts scheduled or sent before and after it, because a post would only fail when it is due. Moving a post with `PATCH /social/posts/{post_id}` is checked the same way. A day's posts spread over the day are never refused.

A scheduled post that only the hourly limit stops is not failed: it goes back to `scheduled`, its `scheduled_time` moves to when the hour frees, and it is published then. No `post.failed` webhook is sent for it. If part of the post already went out, the held accounts are retried automatically once the hour frees.

## Ad changes

Ad changes made through the API or MCP are paced per ad account, so a script or an assistant cannot get the account paused by the ad platform:

* **One at a time.** While one call is changing an ad account, the next call that changes it is answered with `Retry-After: 15`.
* **At most 30 changes in any 5 minutes** per ad account. A call counts once, however much it changes: creating a campaign with its ad set and ad is one change, and so is adding several ads to an ad set. Reads are not counted here.
* **Ads that are created in the background** (`POST /ads/ad-sets/{id}/ads`, a content change with `PATCH /ads/ads/{id}`) count when the call is made. They are then created at a steady pace within Meta's limit, while the next call may already start: read `GET /ads/launches/{id}` until it is finished before changing the same ads again.
* **The ad platform's own limit.** When Meta asks us to slow down for an ad account, calls for that account are answered with how long it asked us to wait. Reads count toward Meta's limit as well as changes.

All three answer `429` with code `AD_ACCOUNT_RATE_LIMITED`, a `Retry-After` header and `error.details.retry_after` in seconds. `error.details.reason` says which it was: `busy`, `api_change_cap` or `platform_limit`. Wait that many seconds, then try once more. Changes made by people in the app are not paced this way.

## Response headers

Every rate-limited response includes these headers. Polling `GET /jobs/{job_id}` is not rate limited and does not carry them.

| Header | Description |
| - | - |
| `X-RateLimit-Limit` | Max requests allowed in the window |
| `X-RateLimit-Remaining` | Requests remaining |
| `X-RateLimit-Reset` | Unix timestamp when the window resets |

## Exceeding a limit

Both request limits return **429 Too Many Requests** with a `Retry-After` header:

```json
{
  "success": false,
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Rate limit exceeded. Retry after 12 seconds."
  }
}
```

### Which 429 it is

A `429` can mean one of these, and they are handled differently:

| Code | Meaning | What to do |
| - | - | - |
| `RATE_LIMIT_EXCEEDED` | You exceeded your own request limit, above. | Back off for `Retry-After` seconds. |
| `PLATFORM_RATE_LIMITED` | A connected platform is temporarily limiting publishing for that account. Nothing to do with your request allowance. | Retry that account after the platform's cooldown. Other accounts are unaffected. |
| `AD_ACCOUNT_RATE_LIMITED` | A change to one ad account has to wait: another change is still running, the account had 30 changes in the last 5 minutes, or the ad platform asked us to slow down. See [Ad changes](#ad-changes). | Wait `error.details.retry_after` seconds, then try once more. Other ad accounts are unaffected. |

### Handling 429 errors

**1. Read the Retry-After header**

The header value tells you how many seconds to wait. For an analytics burst it is 1 second.

**2. Back off and retry**

Use exponential backoff: wait the `Retry-After` value, then double on each subsequent retry.

**3. Spread analytics calls**

If you are hitting the burst limit, space your analytics calls across the minute rather than firing them together.

**4. Optimize your calls**

Batch operations where possible and cache responses to reduce call volume.

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
