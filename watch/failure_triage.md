# Source failure triage

Counts only attempted feed failures. Deferred rate-limited sources retain their previous failure count until actually retried.

| Source | Consecutive observed failures | What to do |
|---|---:|---|
| youtube-UC1g8RAPLVidtYUzZFFiX2GA (HTTP 404) | 505 | Investigate public URL and source schema. |
| reddit-robloxstudio (HTTP 429) | 182 | Rate limited: reduce frequency; do not retry immediately. |
| reddit-robloxdev (HTTP 404) | 154 | Investigate public URL and source schema. |

Never assume a Google News result is original media or that a 200 response proves content quality.
