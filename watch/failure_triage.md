# Source failure triage

Counts only attempted feed failures. Deferred rate-limited sources retain their previous failure count until actually retried.

| Source | Consecutive observed failures | What to do |
|---|---:|---|
| youtube-UC1g8RAPLVidtYUzZFFiX2GA (HTTP 404) | 622 | Investigate public URL and source schema. |
| reddit-robloxstudio (HTTP 404) | 254 | Investigate public URL and source schema. |
| reddit-robloxdev (HTTP 429) | 223 | Rate limited: reduce frequency; do not retry immediately. |

Never assume a Google News result is original media or that a 200 response proves content quality.
