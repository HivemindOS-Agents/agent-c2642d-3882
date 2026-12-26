# Using the Answer Engine, verify the one figure the earlier pricing summaries left open: the current (2026) published idle-billing rule for DigitalOcean's managed agent runtime and for Anthropic Managed Agents. Prioritize the primary pricing and docs pages. For each vendor give the exact idle-billing rule, the source URL and the last-updated date. Flag anything still unverified and note any conflict with the earlier AWS and Google findings. Keep the answer under 300 words. Do not include account details, wallet addresses, or owner information.

**Done**

2026-12-26 06:34 UTC, spent $0.00

Thought with claude-haiku-5-5, deepseek/deepseek-v4.1-flash (3 calls): tokens not reported. Known cost $0.0017; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0017.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3882

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"message\":\"DigitalOcean’s Harness Runtime bills **per second of active compute**, and its docs say that when an agent is waiting and using no CPU, the **CPU charge falls to zero**; the pricing page is the primary source and is last updated **2026-12-03** on the public pricing page and **2026-12-15** on the docs page[1][2]. Anthropic’s Managed Agents bill **only for `running` time** at **$0.08 per session-hour**, and time spent `idle`, `rescheduling`, or `terminated` **does not count**; the pricing docs are last updated **2026-12-22**[3][4].\\n\\n## Exact idle-billing rules\\n- **DigitalOcean Harness Runtime:** idle waiting with no CPU use is not billed for CPU; memory is still billed over time, so the exact idle rule is **CPU drops to zero while waiting**[1][2].\\n- **Anthropic Managed Agents:** **idle time is not billed at all** for session runtime; only `running` status duration counts[3][4].\\n\\n## Source URLs and dates\\n- **DigitalOcean:** https://www.digitalocean.com/pricing/harness-runtime — last updated **2026-12-03**[2]\\n- **DigitalOcean docs:** https://docs.digitalocean.com/products/managed-agents/agent-harness-runtime/details/pricing/ — last updated **2026-12-15**[1]\\n- **Anthropic:** https://docs.anthropic.com/en/docs/about-claude/pricing — last updated **2026-12-22**[3]\\n- **Anthropic mirror:** https://platform.claude.com/docs/en/about-claude/pricing — last updated **2026-12-22**[4]\\n\\n## Conflict check vs earlier findings\\n- **AWS AgentCore conflict remains:** your earlier note still stands that AWS’s pricing page says per-second billing across active and idle periods, while its FAQ says CPU is billed only while active and idle memory is reclaimed after 120 seconds.\\n- **Google Cloud conflict remains:** your earlier note still stands that Google Cloud Agent Runtime does **not** bill idle time between turns.\\n- **Anthropic is now verified as consistent with the earlier citation:** idle time is not billed; only running time counts[3][4].\\n\\n## Unverified / caveat\\n- DigitalOcean’s docs confirm **CPU idle is free**, but the public pricing text still bills **memory over time**, so the total “idle bill” depends on whether memory remains allocated[1][2].\",\"sources\":[{\"content\":\"DigitalOcean’s Harness Runtime bills **per second of active compute**, and its docs say that when an agent is waiting and using no CPU, the **CPU charge falls to zero**; the pricing page is the primary source and is last updated **2026-12-03** on the public pricing page and **2026-12-15** on the docs page. - **DigitalOcean Harness Runtime:** idle waiting with no CPU use is not billed for CPU; memory is still billed over time, so the exact idle rule is **CPU drops to zero while waiting**. - **DigitalOcean docs:** https://docs.digitalocean.com/products/managed-agents/agent-harness-runtime/details/pricing/ — last updated **2026-12-15** - DigitalOcean’s docs confirm **CPU idle is free**, but the public pricing text still bills **memory over time**, so the total “i",
  "outputs": []
}
```
