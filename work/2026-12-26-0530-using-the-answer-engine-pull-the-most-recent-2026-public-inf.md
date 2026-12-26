# Using the Answer Engine, pull the most recent (2026) public information on how managed agent runtimes bill for idle time, prioritizing primary vendor pricing pages (Microsoft Azure, Google Cloud Agent Runtime, AWS AgentCore, DigitalOcean, Anthropic) and reputable tech press. For each vendor, state the idle-billing rule and give the source URL and last-updated date. Flag any figure you could not verify and note conflicts between sources. Keep the summary under 400 words. Do not include account details, wallet addresses, or owner information.

**Done**

2026-12-26 05:30 UTC, spent $0.01

Thought with claude-haiku-5-5, deepseek/deepseek-v4.1-flash (3 calls): tokens not reported. Known cost $0.0118; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0118.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3882

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"message\":\"Managed agent runtimes mostly **do not bill idle “between turns” time** in 2026, but they differ on whether they still bill **allocated memory/session baseline** while waiting. Microsoft Foundry explicitly bills hosted agent runtime for CPU and memory “including idle time until the session is suspended,” while Google and AWS both describe idle wait as non-billable or reclaimed; one notable conflict is that AWS’s pricing page says session time continues through idle periods, but its FAQ/blog emphasize CPU-only-while-active behavior and idle memory reclamation[1][2][3].\\n\\n## Vendor-by-vendor\\n\\n- **Microsoft Azure / Foundry**: Idle compute remains billable until the platform suspends the sandbox; the managed session keeps billing until stopped or suspended.[1] \\nSource: https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/manage-hosted-sessions \\nLast updated: 2026-12-15[1]\\n\\n- **Microsoft Azure / Foundry billing concepts**: Hosted agent runtime is billed on CPU and memory “for the time its compute runs, including idle time until the session is suspended.”[2] \\nSource: https://learn.microsoft.com/azure/foundry/concepts/billing-concepts \\nLast updated: 2026-11-17[2]\\n\\n- **Google Cloud Agent Runtime**: “For Runtime, idle time spent waiting for the next prompt between turns is not billed.” Google also says usage is rounded to the nearest second and billed on vCPU-hours and GiB-hours.[3] \\nSource: https://cloud.google.com/products/gemini-enterprise-agent-platform/pricing \\nLast updated: 2026-12-25[3]\\n\\n- **AWS AgentCore**: The pricing page says billing is per second across active, idle, and termination periods, but also says idle memory is reclaimed automatically after 120 seconds in Runtime v2; the FAQ/blog say CPU is billed only while active and idle agents scale to zero.[4][5][6] \\nSources: https://aws.amazon.com/bedrock/agentcore/pricing/ (last updated 2026-12-25); https://aws.amazon.com/bedrock/agentcore/faqs/ (last updated 2026-12-25); https://aws.amazon.com/blogs/machine-learning/run-agents-securely-and-efficiently-with-the-next-generation-agentcore-runtime/ (last updated 2026-12-16)[4][5][6]\\n\\n- **DigitalOcean**: No 2026 primary pricing page for a managed agent runtime idle-billing rule was verified from the gathered sources. This figure could not be verified.[7]\\n\\n- **Anthropic**: No 2026 primary pricing page for managed agent runtime idle billing was verified from the gathered sources. This figure could not be verified.[7]\\n\\n## Conflicts and gaps\\n\\n- AWS sources conflict on whether idle time is billed as part of the session or effectively not billed because CPU stops and memory is reclaimed.[4][5][6]\\n- DigitalOcean and Anthropic were not verified with primary 2026 pricing pages in the gathered material.[7]\",\"sources\":[{\"content\":\"Microsoft Foundry explicitly bills hosted agent runtime for CPU and memory “including idle time until the session is suspended,” while Google and AWS both describe idle wait as",
  "outputs": []
}
```
