# Better Stack Pricing Explained: What Does It Cost, Which Plan Do You Need, and When Do the Add-Ons Break the Budget?

Better Stack doesn't sell three tidy tiers. It charges **$29 per responder per month on annual billing ($34 monthly)** for anyone who can be paged, gives telemetry-only team members a $0 seat, and then meters everything else: monitors in blocks of 50, status pages per page, subscribers per 1,000, and logs/traces/metrics by the gigabyte or in prepaid bundles. A small team with one person on call and the smallest US bundle lands near **$74/month**; a 15-person team that adds a private SSO status page and a real subscriber list can hit **$340/month** before telemetry.

Below is the full price list as it stands, three worked totals, the four places the bill surprises people, and a straight answer on when PagerDuty is cheaper.

## Quick buying guide

> Most small teams need two line items: one Responder seat per person who carries the pager, plus the smallest telemetry bundle (Nano, **$45/month in the US**, **$30/month in Europe**). Engineers who only read logs and dashboards join free. If you already pay for Datadog or Grafana and only want paging, Better Stack is not the cheap option.

👉 [Check the current Better Stack price list and build your own total](https://betterstack.com/pricing?ref=b-kaxc)

## Every line item on the Better Stack price list

Better Stack bills four separate meters. The table below is the whole public price list, not a selection.

| Item | What it includes | Monthly billing | Annual billing | Buy |
| --- | --- | --- | --- | --- |
| Free plan | 10 monitors & heartbeats, 1 status page, Slack + email alerts, 3 GB logs and 3 GB traces kept 3 days, 30 GB metrics, 100,000 exceptions, 5,000 session replays | $0 | $0 | [Start on the free plan](https://betterstack.com/pricing?ref=b-kaxc) |
| Responder seat | On-call schedules and escalations, unlimited phone call and SMS alerts, push/email, iOS and Android apps, calendar sync, incident timelines; $9/responder/month extra for Slack and Teams channel workflows | $34/responder | $29/responder | [Price a responder seat](https://betterstack.com/pricing?ref=b-kaxc) |
| Team member (telemetry only) | Dashboards, logs and traces access, no paging duties | $0 | $0 | [See seat rules](https://betterstack.com/pricing?ref=b-kaxc) |
| Telemetry bundle — Nano | 40 GB each of logs, traces and metrics, 30-day log retention | $45 US / $30 EU / $105 SG | $38 US / $25 EU / $88 SG | [Compare telemetry bundles](https://betterstack.com/pricing?ref=b-kaxc) |
| Telemetry bundle — 160 GB tier | 160 GB each of logs, traces and metrics | Region-dependent | $150 US / $350 SG | [Compare telemetry bundles](https://betterstack.com/pricing?ref=b-kaxc) |
| Telemetry bundle — 340 GB tier | 340 GB each of logs, traces and metrics | Region-dependent | $315 US / $735 SG | [Compare telemetry bundles](https://betterstack.com/pricing?ref=b-kaxc) |
| Telemetry bundle — 700 GB tier | 700 GB each of logs, traces and metrics | Region-dependent | $630 US / $1,470 SG | [Compare telemetry bundles](https://betterstack.com/pricing?ref=b-kaxc) |
| 50 extra monitors | On top of the 10 included; 30-second checks, keyword, SSL, DNS, port checks | $25 | $21 | [Add monitor capacity](https://betterstack.com/pricing?ref=b-kaxc) |
| 10 extra heartbeats | Cron and job monitoring on top of the 10 included | $20 | $17 | [Add heartbeat capacity](https://betterstack.com/pricing?ref=b-kaxc) |
| Extra public status page | One page included | $15/page | $12/page | [Price additional status pages](https://betterstack.com/pricing?ref=b-kaxc) |
| Extra 1,000 status page subscribers | 1,000 included | $40 | $40 | [Check subscriber pricing](https://betterstack.com/pricing?ref=b-kaxc) |
| Status page password | Private page behind a password | $50/page | $42/page | [Price a private status page](https://betterstack.com/pricing?ref=b-kaxc) |
| Status page SSO, IP allowlist or white-label | Each sold separately at the same rate | $250/page each | $208/page each | [Price status page access control](https://betterstack.com/pricing?ref=b-kaxc) |
| Slack / Teams channel workflows | One channel or thread per incident | $9/responder | $9/responder | [Add Slack incident workflows](https://betterstack.com/pricing?ref=b-kaxc) |
| Call routing number | A phone number that pages the on-call person | $250/number | $208/number | [See call routing pricing](https://betterstack.com/pricing?ref=b-kaxc) |
| Audit logs | Enterprise security line | $250 | $208 | [See audit log pricing](https://betterstack.com/pricing?ref=b-kaxc) |
| Reporting and analytics | MTTA, MTTR and SLA reports | $5/member | $4/member | [See reporting pricing](https://betterstack.com/pricing?ref=b-kaxc) |
| Okta or Azure SSO for the app | Google SSO included free | $5/user | $5/user | [See SSO pricing](https://betterstack.com/pricing?ref=b-kaxc) |
| Data in your own bucket | Keep telemetry in your storage | $250 | $208 | [See bring-your-own-bucket pricing](https://betterstack.com/pricing?ref=b-kaxc) |

Three things this table makes obvious. There is no published price for a Team, Business or Enterprise plan; enterprise is a custom quote. Annual billing saves roughly two months. And the $0 team member seat is real, which is why the per-responder model looks cheap next to tools that charge every engineer.

## What three real setups actually cost

The seat price is not the bill. These are sums of printed prices at annual rates, US region, one included status page.

| Setup | Components | Monthly total |
| --- | --- | --- |
| 5 responders, 1 page | 5 × $29 | $145 |
| 15 responders, 1 page | 15 × $29 | $435 |
| 40 responders, 1 page | 40 × $29 | $1,160 |
| 5 responders + second page, password | $145 + $12 + $42 | $199 |
| 15 responders + second page, password | $435 + $12 + $42 | $489 |
| 40 responders + second page, password | $1,160 + $12 + $42 | $1,214 |
| 5 responders + second page, SSO | $145 + $12 + $208 | $365 |
| 15 responders + second page, SSO | $435 + $12 + $208 | $655 |
| 40 responders + second page, SSO | $1,160 + $12 + $208 | $1,380 |

A 15-person team that adds SSO on a second page and 4,000 status page subscribers pays **$435 + $12 + $208 + $120 = $775/month** before a single gigabyte of logs. Compared with the bare seat bill, that is a jump of roughly 78% once you include the subscriber overage. The seat model is generous; the status page model is not.

👉 [Build your seat count and add-ons into one total](https://betterstack.com/pricing?ref=b-kaxc)

## Telemetry and logs: three separate pools, not one allowance

Each bundle names one GB figure, but logs, traces and metrics are three independent pools. Buying 40 GB does not give you 120 GB to spend however you like. Every bundle includes 30-day log retention; error tracking and session replay are printed as separate blocks with a 90-day window.

US metered rates, if you go past a bundle: **$0.15/GB ingest plus $0.08/GB/month retention**, which works out to about $0.23 for one extra gigabyte held a month. Sentry charges $0.50/GB after its included 5 GB, so Better Stack's per-GB rate is roughly a third of that at small volumes.

The bundle math is where the annual discount gets odd. The page prints 22% off on Nano, 23% on Mega and 25% on Tera. Nano's US price actually falls from $45 to $38, about 16%; Mega and Tera fall about 16% too. The advertised percentage is larger than the gap between the two columns. Budget off the dollar figures, not the badge.

Two open questions the page does not answer: whether a 30-second check interval counts as one monitor, and whether a responder seat can be added to the free plan at all. Ask support before you architect around either.

## Four places the bill grows faster than you expect

**Status page access control is priced per page, per feature.** Password is $42/page on annual billing. SSO, IP allowlisting and white-label are **$208/page each**, and they are separate line items, not a bundle. A page that needs SSO and white-label costs $416/month on annual billing before subscribers.

**Subscribers are metered in thousands.** 1,000 are included at $40 per additional 1,000, monthly or annual, same price. A B2B product with 4,000 customer admins on the list adds $120/month with no discount for annual commitment.

**Monitors are sold in blocks of 50.** Sixty monitors use the 10 free plus one full block, so you pay for 60 and get 50 extra. There is no per-monitor option.

**Slack workflows are per responder, not per workspace.** $9 per responder per month on top of the $29 seat takes a 10-person on-call rotation from $290 to $380.

## Better Stack vs PagerDuty, incident.io, Rootly and Opsgenie

Seat prices, annual billing, checked against each vendor's published pricing.

| Tool | Entry on-call seat | What's included at that price | Status page |
| --- | --- | --- | --- |
| Better Stack | $29/responder | Paging, on-call, 10 monitors, 1 status page, logs and traces as a product | 1 included, extras per page |
| PagerDuty Professional | $21/user | Paging and incident response | Sold separately |
| PagerDuty Reliability Platform Starter | ~$23/seat ($2,800/yr, 10-seat cap) | Paging plus platform features | Private and external pages included |
| PagerDuty Reliability Platform Essential | ~$50/seat ($12,000/yr, 20 seats) | Full platform | Included |
| incident.io Team | $25 ($15 + $10 on-call) | Incidents plus on-call | 1 public page |
| incident.io Pro | $45 ($25 + $20 on-call) | Incidents plus on-call | 1 public, 1 internal |
| Rootly On-Call Essentials | $20 | On-call only | With Incident Response tier |
| Rootly with Incident Response | $40 | On-call plus incidents | 1 external, 1 internal |
| Squadcast (SolarWinds) Pro | $15 | On-call | From Premium |
| Grafana Cloud IRM | $20/active user + $19 platform | On-call and incidents | Via Atlassian Statuspage |
| Opsgenie Standard | $19.95 (closed to new customers) | Paging | Not included |

Ten people on call, annual billing: Better Stack $290/month, $380 with Slack workflows. PagerDuty Professional $210/month. Opsgenie Standard $199.50/month.

PagerDuty Professional is cheaper per seat and does not run uptime checks itself. If you already own monitoring and logging, that $8/seat gap is real money and Better Stack's bundled monitors are wasted on you. The comparison flips when you would otherwise buy a monitoring tool and a status page separately, and flips back when you need private pages or a large subscriber list, because those are per-page and per-1,000 charges here and included in PagerDuty's Reliability Platform tiers.

Opsgenie is not a live option for new buyers. Atlassian stopped selling it on 4 June 2025 and ends support on 5 April 2027, which puts a hard deadline on any migration decision you make this year.

👉 [Compare Better Stack's seat price against your current paging bill](https://betterstack.com/pricing?ref=b-kaxc)

## Who should not buy Better Stack

**You already have monitoring and logging you're happy with.** You'd be paying for a bundled product you don't use. PagerDuty Professional at $21 or Squadcast Pro at $15 covers paging for less.

**You need HIPAA.** Better Stack states plainly that it is not HIPAA compliant. SOC 2 Type 2 and GDPR are covered, data sits in EU regions in DIN ISO/IEC 27001-certified data centers by default, encryption is AES-256 at rest and TLS in transit, and payments run through Stripe. None of that substitutes for a BAA.

**You want a single public status page and modest paging.** A password-protected page at $42/month is fine; the moment you need company SSO on it, $208/month per page makes smaller competitors with private pages in the base plan cheaper.

**You need enterprise terms today.** There is no published Team, Business or Enterprise price. Custom quote means a sales cycle.

## The page also sells servers now

Better Stack's pricing page carries a Compute section: cloud servers marketed as enterprise hardware at a fraction of AWS pricing, managed PostgreSQL with pgvector, PostGIS and hypopg, plus MySQL, Valkey, ClickHouse and Kafka, Mac minis, and GPUs. Sample annual prices: H100 80GB in us-west-2 at **$1,915.06/month** ($3.32/hr), B200 180GB at **$3,343.54/month**, a Mac mini M66 at **$208.33/month**, PostgreSQL PG1 with 64 GB NVMe at **$53.23/month**. IPv4 is $2.50/month, IPv6 free, and the first 5,000 GB of outbound traffic is free.

Every GPU and Mac tier is marked sold out. Treat this as a section that exists, not capacity you can buy today.

## How to decide

- **One to three people on call, no existing monitoring** → one Responder seat each plus Nano in your region. $74–$103/month in the US, $59–$88 in Europe.
- **A team under 10, paging only, monitoring already handled** → PagerDuty Professional or Squadcast Pro is cheaper per seat.
- **You need a customer-facing status page** → one public page is included; budget $42/month for a password and $208/month per page if SSO or white-label is a requirement.
- **You are replacing Opsgenie** → the 5 April 2027 support cutoff gives you a deadline; Better Stack makes sense if you also want monitors and logs in the same bill.
- **Logs above a terabyte a month** → price the overage against the next bundle tier rather than assuming the bundle is cheaper.

Before you check out, confirm three things with support: whether your check interval counts as one monitor, whether a responder seat can be attached to the free plan, and what your region's bundle price is after the annual discount, since the printed percentage and the actual dollar gap don't match. Most products carry a 60-day money-back guarantee, so a wrong bundle size is recoverable; a wrong status page tier is a monthly line you'll stare at for a year.

👉 [Start with the free plan or price your responder seats](https://betterstack.com/pricing?ref=b-kaxc)
