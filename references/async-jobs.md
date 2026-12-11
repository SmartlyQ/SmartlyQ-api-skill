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

# Async Jobs

> How long-running operations work with the job queue.

## Overview

Some API operations (article generation, video creation, image generation, presentation generation) are **asynchronous**. Instead of returning the result immediately, the API returns a `job_id` that you poll until the result is ready.

## Job lifecycle

```
POST /articles/generate
     │
     ▼
202 Accepted → { "job_id": "job_abc123", "status": "pending" }
     │
     ▼  (poll every 3-5 seconds)
GET /jobs/job_abc123
     │
     ├── { "status": "processing" }   ← still working
     ├── { "status": "completed", "result": { ... } }  ← done
     └── { "status": "failed", "error": { ... } }  ← error
```

## Polling for results

```bash
curl https://api.smartlyq.com/v1/jobs/job_abc123 \
  -H "Authorization: Bearer sqk_live_xxxxxxxxxxxx"
```

### Job statuses

| Status | Meaning |
| - | - |
| `pending` | Queued, not yet started |
| `processing` | Actively running |
| `completed` | Done — `result` field contains the output |
| `failed` | Error — `error` field explains what went wrong |
| `cancelled` | Job was cancelled via `POST /jobs/{job_id}/cancel` |

## Webhooks (alternative)

Instead of polling, configure a [webhook](https://docs.smartlyq.com/guides/webhooks.md) to receive a notification when the job completes.

This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
