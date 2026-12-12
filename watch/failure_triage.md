# Source failure triage

Counts only attempted feed failures. Deferred rate-limited sources retain their previous failure count until actually retried.

| Source | Consecutive observed failures | What to do |
|---|---:|---|
| youtube-UC1g8RAPLVidtYUzZFFiX2GA (HTTP 404) | 457 | Investigate public URL and source schema. |
| reddit-robloxstudio [cooling down — not retried] (HTTP 429) | 156 | Rate limited: reduce frequency; do not retry immediately. |
| reddit-robloxdev (HTTP 404) | 126 | Investigate public URL and source schema. |
| brock-tiktok [cooling down — not retried] (HTTP 429) | 1 | Rate limited: reduce frequency; do not retry immediately. |
| x-ui [cooling down — not retried] (HTTP 429) | 1 | Rate limited: reduce frequency; do not retry immediately. |

Never assume a Google News result is original media or that a 200 response proves content quality.
