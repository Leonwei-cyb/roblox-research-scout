# Source failure triage

Counts only attempted feed failures. Deferred rate-limited sources retain their previous failure count until actually retried.

| Source | Consecutive observed failures | What to do |
|---|---:|---|
| youtube-UC1g8RAPLVidtYUzZFFiX2GA (HTTP 503) | 448 | Investigate public URL and source schema. |
| reddit-robloxstudio [cooling down — not retried] (HTTP 429) | 155 | Rate limited: reduce frequency; do not retry immediately. |
| reddit-robloxdev (HTTP 404) | 117 | Investigate public URL and source schema. |
| youtube-UCjiPEaapiHbJMoAdi_L8fNA (HTTP 503) | 2 | Investigate public URL and source schema. |
| youtube-UCl-BrQMfynC7mpPDsg6MqlQ (HTTP 503) | 2 | Investigate public URL and source schema. |
| brock-tiktok [cooling down — not retried] (HTTP 429) | 1 | Rate limited: reduce frequency; do not retry immediately. |

Never assume a Google News result is original media or that a 200 response proves content quality.
