# Source failure triage

Counts only attempted feed failures. Deferred rate-limited sources retain their previous failure count until actually retried.

| Source | Consecutive observed failures | What to do |
|---|---:|---|
| youtube-UC1g8RAPLVidtYUzZFFiX2GA (HTTP 404) | 521 | Investigate public URL and source schema. |
| reddit-robloxstudio (HTTP 429) | 186 | Rate limited: reduce frequency; do not retry immediately. |
| reddit-robloxdev (HTTP 404) | 170 | Investigate public URL and source schema. |
| brock-x (HTTP 429) | 1 | Rate limited: reduce frequency; do not retry immediately. |
| roblox-dev-scripts (HTTP 429) | 1 | Rate limited: reduce frequency; do not retry immediately. |

Never assume a Google News result is original media or that a 200 response proves content quality.
