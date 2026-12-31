---
name: free-tier-optimizer
description: "Estimate how many users an app can support on free tiers, find the first quota or performance bottleneck, and prioritize fixes. Use for stack selection, apps in development, or unexpected usage spikes. 适用于免费额度估算、技术选型、项目性能优化和出站流量排查。"
metadata:
  version: "1.0.0"
---

# Free Tier Optimizer

Answer in the user's language. For Chinese requests, use plain Chinese and explain unfamiliar abbreviations. Match the user's units and preserve exact provider metric names where helpful.

Start with one user action and a clear definition of success. Maximize sustainable usage within the available free allowances while preserving functionality, responsiveness, privacy and data integrity. If the user already has a traffic target, prioritize the experience at that scale. Explain trade-offs when the goals conflict.

## Start with the available evidence

- **Idea or prototype.** Sketch the simplest viable architecture and one alternative. Model light, typical and heavy usage. If no provider is selected, first estimate required requests, bytes and storage, then compare eligible free plans.
- **Existing code.** Read project rules and follow a real entry point through one success and one failure or recovery. Identify which services actually participate. An installed SDK alone does not establish usage.
- **Live product.** Calibrate against authorized aggregate measurements. Separate users from previews, bots, tests, scheduled jobs and shared accounts. For a spike, separate user growth, activity per user, consumption per action and changes to billing definitions.

Give an initial finding from what is available. If a missing fact changes the priority, ask one focused question. When the answer is unknown, continue with explicit ranges.

## Find the binding constraint

1. Trace up to three important actions. Compare first use, repeat use, reopening, stale cache and a read after a write. Include slower devices, poor networks and long account histories when relevant. Record time to usability, success rate and resources per successful action.
2. Check official terms and dates for the actual plan, including eligibility, shared scope, units, reset time and overage behavior. Separate ongoing free allowances, trial credits and paid quotas. Public plan limits cannot establish a private account balance. Label missing data and avoid invented prices.
3. Use [capacity calculations](references/capacity.md) to estimate the remaining period, a full period, peak demand and storage growth separately. Identify the first limit likely to run out and the tightest constraint at the target scale. Give a range and the most valuable next measurement.
4. Distinguish quota capacity from demonstrated performance. If peak requests time out, investigate queueing and the longest dependency chain. If users are fast but bandwidth is running out, prioritize bytes per successful action. Without peak and latency evidence, label capacity as a quota estimate.

## Choose a change that improves the whole product

- **Requests.** Check repeated initialization, duplicate in-flight work, polling and unbounded retries. Preserve account, permission, version and cancellation boundaries when sharing results.
- **Bandwidth.** Look for full-history refreshes, large responses, unused fields and repeated media downloads. Compare deltas, pagination, conditional requests, compression and lazy loading. Check upstream database traffic separately from bytes received by the browser.
- **Startup.** Identify work blocking the first interaction. Reuse local content only with valid authorization. Preserve drafts and newer writes during background refreshes. Respect denial, expiry and account changes. Protect unsynced data under storage pressure.
- **Compute and memory.** Check full dataset parsing, duplicate objects, concurrent decompression and cold starts. Compare precomputation, keyed reads and bounded concurrency. Report bundle size, peak runtime memory, CPU time and elapsed time separately.
- **Architecture.** Before adding a service, include cross-provider traffic, extra reads and writes, cache invalidation, latency and maintenance. Follow provider terms. Never suggest evading limits through multiple accounts.

Change one attributable group of factors at a time. Recalculate all affected resources and name the next bottleneck. Stop when the target and experience are met. Give a trigger for reassessment.

## Verify and communicate

Lead with the first constraint, the likely impact and the first fix. Offer up to three priorities with effort, expected net benefit, risk and rollback. Use the [assessment template](references/report.md) as needed. If free plans cannot meet the goal, quantify the gap and explain what can be achieved with no additional spend.

Compare equivalent outcomes with the same data volume, device, network and user mix. Check correctness, permissions, persistence and recovery. Report sample size, success rate, typical and slow response times and measured usage. Use raw observations for small samples. Separate measurements, projections and unknowns.

Start read-only and local. This skill grants no permission to access accounts, change files, spend money, run load tests or deploy. Follow project rules. Before authorized online experiments, bound requests, retries, cost and duration. Stop on abnormal usage. Use only necessary, sanitized data. Leave routine release procedures to the project.
