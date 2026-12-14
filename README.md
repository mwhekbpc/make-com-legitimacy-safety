# Is Make.com Legit? Is It Safe to Connect Your Accounts, Will You Get Surprise Charges, and Is the Free Plan's 1,000 Credits Enough to Judge?

Yes, Make.com is legit. It's a Czech-founded automation platform that has been operating since 2015 (first as Integromat, renamed Make in 2022), it's owned by the process-mining company Celonis, and it holds SOC 2 Type II and SOC 3 certifications with GDPR compliance and AES-256 encryption. ScamAdviser's check on the domain — registered in 1997, ranked 180th on Tranco, valid SSL — concludes it is "very likely not a scam but legit and reliable."

Two real problems aren't scams, though, and you should know them before you register: Make's credit-based billing can produce charges you didn't anticipate, and a vocal group of Trustpilot reviewers can't get help when billing goes wrong. This article covers both, plus what the plans actually cost and how to try it without spending anything.

## The short version

> Most people should start on the **Free plan**: 1,000 credits a month, 2 active scenarios, no credit card, no time limit. If it fits your workflows after a couple of weeks, Core costs $9–$12/month billed yearly (Make's own pages currently show two price sets; the checkout page is the final word).

👉 [Start free with 1,000 credits, no card required](https://www.make.com/en/register?pc=mation)

## Why Make.com is legit

The company behind it is verifiable at every layer. Make launched in Prague in 2015 as Integromat, was acquired by Celonis in October 2020, and rebranded to Make in February 2022. The make.com domain itself dates back to July 1997, according to WHOIS records checked by ScamAdviser, which also notes a valid SSL certificate and a Tranco ranking of 180 — a signal of real, sustained traffic rather than a fly-by-night site.

Independent reviewers back this up:

- **Hlido** scored Make **90/100 ("VITAL")** as of October 21, 2026, citing "strong performance, extensive integration options, and user-friendly design." It states it never takes payment for rankings, captures C2PA-signed evidence during testing, and — importantly for a "legit" check — records **no reliability incidents** in its incident registry.
- **Lindy's** detailed 2026 review answers "Is Make.com legit?" with a flat "Yes," rating it 4/5.

Make itself reports 500,000+ teams using the platform. On the security side, it has completed SOC 2 Type II and SOC 3 audits, complies with GDPR, encrypts data in transit and at rest (AES-256 at rest), and offers SSO and access controls that satisfy security reviews.

## Is it safe to hand Make your app credentials?

Connecting accounts is the step where "legit" becomes personal: you're authorizing Make to act inside your Gmail, Slack, or CRM. The certifications above apply here — SOC 2 Type II specifically covers how a vendor handles customer data and systems, not just marketing claims.

One caveat worth knowing: the strongest admin controls are gated behind the Enterprise plan. ISO 27001 certification, SSO, audit logs, and a 99.5% uptime SLA apply to Enterprise customers only. If you're a solo user on Core or Pro, you're trusting Make's platform-level security without those organization-level controls. For most individuals that's a normal trade-off, but compliance teams will want the Enterprise conversation before any rollout.

## Why G2 says 4.6 and Trustpilot says 2.5

This split is the most useful signal in any Make review, and it explains the "legit but be careful" answer precisely.

- **G2: 4.6/5** from about 470 reviews (checked November 2026). Reviewers here write mostly about daily use of the visual builder — Routers, iterators, error handlers — and rate it highly.
- **Trustpilot: 2.5/5** from 171 reviews (November 7, 2026), with **49% five-star and 36% one-star**. The one-star reviews cluster around unexpected charges, cancellations that failed, and difficulty reaching a human. Make replies to about 90% of negative reviews, usually within a week.
- **Capterra: 4.8/5** from roughly 400 reviews, with "Ease of use" the lowest sub-score at 4.3.

The pattern: people rating the product give it 4.6–4.8; people rating the billing and support experience give it 2.5. A scam produces bad scores everywhere. This looks like a real product with a billing model that surprises people.

A Trustpilot reviewer named Fabien C. wrote: "There is no support with this company, and the only way to contact anyone is for sales!!!" (Make's care team publicly replied that it had taken the case.) On the other side, another reviewer described a billing problem being resolved as "responsive, attentive, and genuinely human," and a July 2026 reviewer called his billing fix "very quickly and professionally." Both kinds of experience exist; the difference is often whether you catch the billing issue early.

## Every plan and what it costs

Make prices plans by a credit volume you pick from a slider, starting at 10,000 credits/month. As of November 2026, **Make's own pages display two price sets** — a lower set (e.g. Core at $9/month yearly) on its comparison page and a higher set marked "Save 25%" on the pricing page. No official price-change announcement has been found, so both are listed below and you should treat the checkout page as final.

| Plan | Credits included | Annual billing | Monthly billing | Key differences | Link |
| --- | --- | --- | --- | --- | --- |
| Free | 1,000/mo | $0 | $0 | 2 active scenarios, 15-min minimum schedule, 5-min execution cap | [Start free](https://www.make.com/en/register?pc=mation) |
| Core | 10,000/mo | $9 or $12/mo | $10.59 or $16/mo | Unlimited scenarios, minute-level scheduling, Make API access | [Get Core](https://www.make.com/en/register?pc=mation) |
| Pro | 10,000/mo | $16 or $21/mo | $18.82 or $28/mo | Log search and debugging tools for volume builders | [Get Pro](https://www.make.com/en/register?pc=mation) |
| Teams | 10,000/mo | $29 or $38/mo | $34.12 or $51/mo | Shared scenarios, roles, templates | [Get Teams](https://www.make.com/en/register?pc=mation) |
| Enterprise | Custom | Custom | Custom | SSO, audit logs, ISO 27001 program, 99.5% SLA, overage protection | [Talk to sales via registration](https://www.make.com/en/register?pc=mation) |

All plans include 3,500+ app integrations, unlimited users, and standard apps; Enterprise unlocks apps like NetSuite. One more discount to know about: Make's startup program gives startups with up to $5 million in funding the Teams plan free for six months, then 50% off for three.

👉 [Create a free account and check the current price on checkout](https://www.make.com/en/register?pc=mation)

## What credits actually cost you

This is the part most reviews skip, and it's where the Trustpilot complaints come from. In August 2025, Make renamed its billing unit: "credits replaced operations as the term for Make's billing unit." Old reviews and tutorials saying "operations" mean the same thing.

The rules that determine your real bill:

- **Every module action is 1 credit** — adding a spreadsheet row, fetching email data. Most apps cost 1; some AI modules cost more. One run can cost anywhere from 2 to thousands of credits.
- **Trigger checks burn credits too.** A polling trigger counts a credit each time it checks for data, even when it finds nothing. A scenario polling every 15 minutes runs 2,880 checks a month per scenario.
- **Test runs bill the same as live runs.** Debugging isn't free.
- **Modules after an iterator bill per array item.** One iterator over a 500-row sheet multiplies every downstream module by 500.
- **Routers and error handlers are free** — Make's genuinely good deal compared to per-task competitors.
- **Extra credits cost 25% more** than plan credits. Unused credits expire at the end of each cycle, and only Enterprise gets overage protection.
- **When credits run out, scenarios stop.** Webhooks queue up to your allowance, and scheduled scenarios resume from the last successful run once you add credits.

And the failure mode one G2 reviewer (Melissa C.) described: an accidental infinite loop can "zap all your credits and even go into a deficit" — her next purchase went toward covering the deficit first. Make also auto-deactivates a scenario once errors exceed the limit you set, which is protective if you configure it and surprising if you don't.

**A worked example:** five scenarios, 750 runs/month, two module actions each, with instant (webhook) triggers: 750 × (1 trigger check + 2 actions) = 2,250 credits — comfortably inside Core's 10,000. Switch those to 15-minute polling triggers and the same setup burns roughly 15,900 credits, which jumps you a credit tier. The trigger type alone can move your bill by 7×.

Practical ways to keep the bill down: switch polling triggers to webhooks, place filters before expensive steps, aggregate array items instead of running a module per row, and run new scenarios hourly until the execution log comes back clean twice before tightening the schedule.

## Hidden limits worth knowing before you commit

The Free plan is genuinely free — no card, no time limit — but it's built for evaluation, not production:

- 1,000 credits/month, 2 active scenarios
- Minimum 15-minute interval between scheduled runs
- 5 MB max file size, 5-minute execution cap

That 1,000-credit allowance fits a four-step scenario running about 250 times a month, which is enough to actually test whether Make handles your workflow. Paid plans have no listed trial, though Make occasionally emails single-use coupons for a trial or extra credits.

On paid tiers, the fine print: subscriptions are non-refundable once ordered, and cancelling moves you to Free at the end of your term with unused credits left behind. Free plan accounts also can't use the Make Code App's full allowance or the Make API's higher limits.

The single best habit before going live: **attach an error handler (Retry or Resume) to every module that calls an outside service.** Without one, a temporary network error can deactivate an instant scenario mid-run — another recurring complaint that a two-minute configuration prevents.

👉 [Sign up for Make's free plan and build your first scenario](https://www.make.com/en/register?pc=mation)

## Who Make isn't for

Make is the right tool when your workflows branch, loop over arrays, and need retries or rollbacks — and wrong when they don't. Purely as information, with no links here:

- **Zapier** suits "a two-step automation live today." Its free plan gives 100 tasks on two-step Zaps; Professional runs $19.99/month billed yearly ($29.99 monthly) for 750 tasks, where a task is a completed action and built-in tools like Filter don't bill. It lists 9,000+ apps. You pay more per volume but think about billing less.
- **n8n** bills per workflow run regardless of step count, starting at €20/month billed yearly for 2,500 runs, and can be self-hosted free. High-frequency, long workflows with many steps cost less there than per-credit billing would.
- **Lindy** fits work needing a judgment call each time — an AI teammate in Slack, priced $29.99 or $49.99 per user/month (its own page shows both) with 5,000 pooled credits per seat.

Make also isn't the pick if a usage-varying bill is hard to budget, or if you need phone support when an account breaks.

## FAQ

**Is Make the same as Integromat?**
Yes. Integromat was renamed Make in 2022 after Celonis acquired the company. "Operations" in old reviews equals today's "credits"; your reading of either still applies.

**Is the free plan really free?**
Yes — 1,000 credits a month, no credit card, no time limit. Treat it as a two-to-four-week evaluation window: 1,000 credits deplete fast if a live workflow runs daily, but it's plenty to test whether your scenario works and what it costs per run.

**Can I cancel without hassle?**
Cancelling moves you to the Free plan at the end of your billing term; nothing charges again automatically. Unused credits don't carry over. The failed-cancellation complaints on Trustpilot suggest you cancel from the billing settings yourself and confirm the downgrade, rather than waiting for support.

**Does Make charge for testing?**
Yes. Test runs consume credits exactly like live runs, so build with a cheap trigger and small sample data while debugging.

## The bottom line

Make.com is a legitimate, independently audited platform with a real product behind it — the complaints on Trustpilot are about billing surprises and support, not fraud. Your decision rule:

- **Just evaluating?** Free plan. It costs nothing and asks for nothing.
- **Branching workflows with retries and a steady volume?** Core, billed yearly — and pick your credit tier from the worked example above, not from the plan name.
- **Need SSO, audit logs, or an SLA?** That's Enterprise; contact sales.

Before you pay, confirm two things on the checkout page: your credit volume matches your trigger and iterator math, and you know which of the two price sets you're being charged. If both check out, 👉 [start on Make's free plan and upgrade only when the credit math works](https://www.make.com/en/register?pc=mation).
