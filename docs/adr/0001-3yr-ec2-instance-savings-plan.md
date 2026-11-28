---
status: accepted
---

# 3-year all-upfront EC2 Instance Savings Plan for t4g in us-west-2

The T4g free trial ends 2026-12-31, after which the t4g.small server bills on-demand at $0.0168/h (~$12.26/mo). We bought an **EC2 Instance Savings Plan for the t4g family in us-west-2, 3-year term, all upfront**, committing one t4g.small's worth (~$0.0063/h, ~$166), queued to start 2027-01-01 00:00 UTC. That brings the server to ~$4.61/mo, and the whole bill to ~$9.40/mo. We sized it for a t4g.small rather than the cheaper t4g.nano the research recommended (`docs/research/deployment-options.md`), because a new app with more users may land on this server in 2027. If it doesn't, the same commitment exactly covers two t4g.micros, for example this app server plus a VPN.

A Savings Plan is a commitment to spend a fixed amount per hour. It doesn't reserve a particular server: it is owed every hour until 2029-12-31 whether or not anything runs. Any t4g size draws from it.

## Considered options

- **t4g.nano on-demand, no commitment** (~$7.86/mo with IPv4, ~$283 over 3 years vs ~$338 for this plan). It's cheaper, but has no headroom for the new app. We'd also lose most of a t4g.small's worth of commitment if we downsized to it later.
- **Compute Savings Plan**: covers any family and region, including a move to t9g, for ~15% more (~$25 over 3 years). Rejected because t4g is the cheapest EC2 family at this size (t3a.small +12%, t9g.small and t3.small +24%, on 2026-11-28 pricing).
- **1-year term, or no or partial upfront**: costs more. No upfront saves nothing on flexibility, because the hours are owed either way.
- **Standard reserved instance**: same price, but its size-flexibility arithmetic is fiddly. It could be resold on the marketplace, but that didn't matter at ~$166.

## Consequences

- **We're locked to t4g in us-west-2 through 2029-12-31.** Moving to t9g, Lightsail, containers or another region before then means writing off whatever is left of the commitment. Replacing the instance or changing the OS (AL2023 maintenance ends 2029-06-30) doesn't affect it.
- **Downsizing below a t4g.small's worth of usage wastes the difference.** Growth beyond it is billed on-demand. If the growth sticks, buy an additional plan (plans stack) rather than over-committing up front.
- **Only instance hours are discounted.** Public IPv4 ($3.65/mo per address), EBS, Route 53 and likely T4g Unlimited surplus CPU credits ($0.04/vCPU-hour, not verified either way) are billed on top. A second server adds its own IPv4 and disk.
- **The only way out is deleting the queued purchase before 2027-01-01.** AWS's 7-day return window may not apply to queued plans.
