# Query pack: Multiple ChatGPT web workers \(browser-session orchestration, not API-only\)

Problem-first GitHub search, one bounded run. Not full GitHub coverage: GitHub search returns at most 15 results per query here, ranked by GitHub's own relevance.

- Run: 2026-12-01T09:36:23Z (local)
- API calls: 51 total (graphql 7, rest 44)
- Distinct repos found: 270; inspected: 12

## Rediscovery check (known repos were NOT used as search input)

- Xalzeroph/Charterion: found by queries s1, not inspected
- megamen32/chatgpt-multi: found by queries s1, not inspected
- paritoshv/multi-llm-web-orchestrator: **not found** by this run

## Ranked candidates

| # | Repo @ SHA | Mode | Pack verdict | Score | Why |
|---:|---|---|---|---:|---|
| 1 | [TED-H-com/multi-ai-chat](https://github.com/TED-H-com/multi-ai-chat/tree/ed7953d0d634caf148376e89a432222f32cc44b7) @ ed7953d | browser-session | needs-test | 105 | browser-session orchestration evidence found; needs a pinned source-level reuse test. browser extension manifest targets chat sites \(public/manifest.json\); references chat web apps: chat.openai.com, chatgpt.com, claude.a |
| 2 | [axtonliu/ai-roundtable](https://github.com/axtonliu/ai-roundtable/tree/210a212f8c9111cea01201187fa94d1c9ad54338) @ 210a212 | browser-session | needs-test | 100 | browser-session orchestration evidence found; needs a pinned source-level reuse test. browser extension manifest targets chat sites \(manifest.json\); references chat web apps: chat.openai.com, chatgpt.com, claude.ai, gemi |
| 3 | [creosB/AI-Side-Panel-Extension](https://github.com/creosB/AI-Side-Panel-Extension/tree/e3935eb3342523f9a1bf259edda8f80dd8bc5fdd) @ e3935eb | browser-session | reject | 95 | no license: all rights reserved, ideas only, no code reuse. browser extension manifest targets chat sites \(Source/manifest.json\); references chat web apps: chat.openai.com, chatgpt.com, claude.ai, gemini.google.com; cont |
| 4 | [rajarshidattapy/contextboss](https://github.com/rajarshidattapy/contextboss/tree/959ba97fe4f06970ddbde12de635166f0d18f01b) @ 959ba97 | mixed | needs-test | 95 | drives browser sessions but also calls model APIs; check which path Leon would reuse. browser extension manifest targets chat sites \(extension/manifest.json\); references chat web apps: chat.openai.com, chatgpt.com, claud |
| 5 | [SillySerpent/Dichrome](https://github.com/SillySerpent/Dichrome/tree/8fac1617d1352f62ecf1e32f3ccc8afe690946b6) @ 8fac161 | mixed | needs-test | 95 | drives browser sessions but also calls model APIs; check which path Leon would reuse. browser automation dependency: @​playwright/test; browser extension manifest targets chat sites \(manifest.json\); references chat web ap |
| 6 | [Veverke/bAInder](https://github.com/Veverke/bAInder/tree/ed22774951480303c8abfd79a6eb882b793c7411) @ ed22774 | browser-session | needs-test | 95 | browser-session orchestration evidence found; needs a pinned source-level reuse test. browser automation dependency: @​playwright/test; browser extension manifest targets chat sites \(manifest.json\); references chat web ap |
| 7 | [NateBJones-Projects/OB1](https://github.com/NateBJones-Projects/OB1/tree/238df6cefd307745d1fe49d10b96797903bf25ac) @ 238df6c | browser-session | needs-test | 90 | browser-session orchestration evidence found; needs a pinned source-level reuse test. browser extension manifest targets chat sites \(integrations/chrome-capture-extension/manifest.json\); references chat web apps: chat.op |
| 8 | [Robbings/chatgpt-graph-navigator](https://github.com/Robbings/chatgpt-graph-navigator/tree/a616cefd3fb6764ad25f0d50417fbebe14156660) @ a616cef | browser-session | reject | 90 | no license: all rights reserved, ideas only, no code reuse. browser extension manifest targets chat sites \(manifest.json\); references chat web apps: chat.openai.com, chatgpt.com; content scripts on chat sites |
| 9 | [keyonzeng/prompt\_ark](https://github.com/keyonzeng/prompt_ark/tree/8d4c1b36fd11bc0cf653c3b95cbca276c9c95ccb) @ 8d4c1b3 | mixed | reject | 85 | no license: all rights reserved, ideas only, no code reuse. browser extension manifest targets chat sites \(manifest.json\); references chat web apps: chat.openai.com, chatgpt.com, claude.ai, gemini.google.com; content scr |
| 10 | [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps/tree/416f8569c805fcde6125a2531760637be690f678) @ 416f856 | mixed | needs-test | 85 | drives browser sessions but also calls model APIs; check which path Leon would reuse. browser automation dependency: playwright; authenticated web session wording |
| 11 | [ollama/ollama](https://github.com/ollama/ollama/tree/07798c63ed74a0ec8bfec0d825b01df8350f9bdc) @ 07798c6 | unknown | reject | 50 | no evidence of browser-session orchestration in README, manifests or key source. no signals |
| 12 | [e2b-dev/awesome-ai-agents](https://github.com/e2b-dev/awesome-ai-agents/tree/9596ab1e69fbbb6c95291141c8dab5c181083216) @ 9596ab1 | unknown | reject | 35 | no evidence of browser-session orchestration in README, manifests or key source. no signals |

## Searches

- pack:multi-chatgpt-web-workers:a:strict: ok (15 results)
- pack:multi-chatgpt-web-workers:a:relaxed: ok (15 results)
- pack:multi-chatgpt-web-workers:b:strict: ok (15 results)
- pack:multi-chatgpt-web-workers:b:relaxed: ok (15 results)
- pack:multi-chatgpt-web-workers:c:strict: ok (15 results)
- pack:multi-chatgpt-web-workers:c:relaxed: ok (15 results)
- pack:multi-chatgpt-web-workers:d:strict: ok (15 results)
- pack:multi-chatgpt-web-workers:d:relaxed: ok (15 results)
- pack:multi-chatgpt-web-workers:e:strict: ok (15 results)
- pack:multi-chatgpt-web-workers:e:relaxed: ok (15 results)
- pack:multi-chatgpt-web-workers:f:strict: ok (15 results)
- pack:multi-chatgpt-web-workers:f:relaxed: ok (15 results)
- pack:multi-chatgpt-web-workers:g:strict: ok (15 results)
- pack:multi-chatgpt-web-workers:g:relaxed: ok (15 results)
- pack:multi-chatgpt-web-workers:s1:source: ok (50 results)
- pack:multi-chatgpt-web-workers:s2:source: ok (50 results)
- pack:multi-chatgpt-web-workers:s3:source: ok (50 results)

Verdicts are pack-specific. Only a tested review in findings/reviews can make anything adopt.
