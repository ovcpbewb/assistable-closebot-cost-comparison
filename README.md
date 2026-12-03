# Assistable AI Alternative: What $0.07 a Minute Actually Costs, Where the Break-Even Lands, and a Full CloseBot Plan Comparison

Assistable's first plan with white label and client rebilling is Startup at **$225/month** for three subaccounts. The **$0.07 per minute** on its rate sheet covers voice orchestration and standard text-to-speech; the language model is billed on top, and Assistable's own worked example comes to **$0.09 per minute** before the phone line. A 2,000-minute month lands near **$380**, not the $365 the headline rate implies.

What follows is the full rate card with the arithmetic, the call volumes where Assistable's lower per-minute price finally beats Trillet and Stammer, four limits that matter if you resell, CloseBot's plans side by side, and the rules I would use to choose between them.

> **Quick pick:** agencies reselling to clients need CloseBot's Agency plan, the tier that carries white label, sub-account management and client rebilling, and it comes with a 7-day trial. Running agents for your own business only? The Business plan covers that without the reseller machinery. 👉 [Compare CloseBot's Free, Business and Agency plans](https://app.closebot.com/a?fpr=li87)

## CloseBot's plans, and why the cost model is different

CloseBot bills per message rather than per minute, which makes the comparison against Assistable a different calculation from the start. There are three plan types: Free, Business and Agency.

| Plan | What you get | Message cost | Billing | Start |
| --- | --- | --- | --- | --- |
| Free | 100 messages a month included; pay-as-you-go past that | $0.08 per message over the 100 | Monthly | [Open the Free plan](https://app.closebot.com/a?fpr=li87) |
| Business | 500 messages a month included, and you can raise the ceiling monthly for bulk pricing; overage comes out of your wallet at 2× the per-message rate | Included up to your ceiling | Monthly | [Open Business checkout](https://app.closebot.com/settings?tab=subscription&plan=business&toggle=monthly&fpr=li87) |
| Agency | White label, sub-account management, client rebilling with your own markup | $0.012 per message on the plans page, re-billable to clients | Monthly, with an annual toggle at checkout; 7-day trial | [Open Agency checkout](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Three things about that table need saying out loud.

**The per-message rate is the number to verify before you quote a client.** CloseBot's plans page states $0.012 per message for agencies, while a documentation article published a couple of months earlier lists $0.006. Either the rate moved or the two pages disagree, so confirm the live figure inside your account before you build a markup into a client proposal.

**You bring your own model keys.** CloseBot V2 requires your own Anthropic or OpenAI API key, so token spend lands on your provider bill and is not part of the per-message rate. Budget for it separately, the same way you would budget Assistable's language model line.

**Rebilling runs through two wallets.** Your client tops up a wallet that pays you through your Stripe account; your own wallet pays CloseBot for base usage. Whatever markup you set between those two numbers is your margin. The white-label documentation also covers custom link, logo and favicon, per-account limits, and editing a sub-account's bots on the client's behalf. It notes that sub-accounts do not get CloseBot's help section or support chat, so first-line support is yours.

At 2,000 messages a month the message charge is $24. That is not the same unit as 2,000 voice minutes, and a single text thread is several messages, so run your own average before comparing. If your clients' volume is SMS and chat rather than phone calls, though, the per-minute math in the next section does not apply to you at all.

## What Assistable actually charges

Assistable publishes four plans, and only three of them are usable by a reseller.

| Plan | Client capacity | Price | Notes |
| --- | --- | --- | --- |
| Solo | 1 account | **$97/month** | No white label, no rebilling |
| Startup | 3 subaccounts | **$225/month** | White label, multi-account management, usage rebilling, Stripe prepaid wallets |
| Growth | 10 subaccounts | **$450/month** | Same features, more accounts |
| Agency | Unlimited subaccounts | **$975/month** | 50 concurrent calls |

Annual billing runs **$2,250 / $4,500 / $9,750**, which the pricing page describes as two months free. That is roughly 16.7% off in exchange for paying the year up front.

Usage sits on top of every tier and is where the real cost lives:

| Line item | Rate |
| --- | --- |
| Voice orchestration | $0.050 per call minute |
| Voice base | $0.070 to $0.150 per minute on the rate sheet |
| Language model | $0.0075 to $0.050 per minute (Luna at the low end, GPT-4o at the top) |
| Telephony | $0.015 per minute, or $0 on your own SIP trunk |
| Chat message | $0.020 per message |
| Knowledge base | Billed per query |
| Observation / QA | Add-on |

The headline "+$0.07 per minute" is $0.05 of orchestration plus $0.02 of standard TTS. Add the cheapest language model and you are at $0.0775 before telephony; add the phone line and you are past $0.09. Assistable's own worked example uses $0.09. The two published breakdowns do not reconcile perfectly, which is reason enough to get your rate in writing before you promise a client a price.

A 2,000-minute month on Startup, priced at the floor:

- Assistable: $225 + $155 = **$380** before telephony
- Stammer Pro White Label: $99 + $220 = **$319**
- Trillet Studio: **$219**
- Trillet Agency: **$299**

Assistable is the most expensive of the four at that volume, despite having the lowest per-minute rate.

## Where the break-even sits

The lower per-minute rate only pays back the higher subscription once call volume is large. On published rates, before telephony, Assistable Startup's floor drops below Trillet Studio at roughly **5,800 minutes a month**, below Trillet Agency at roughly **6,700**, and below Stammer Pro at roughly **12,000**.

Below those numbers, the $126 monthly gap between Startup and Trillet Studio is money you do not get back. Above them, Assistable wins on unit economics and keeps winning as volume grows. The Agency tier at $975 with unlimited subaccounts and 50 concurrent calls is a volume product; at three clients it is an expensive way to buy capacity you are not using.

Worth stating fairly: Assistable's HighLevel integration is the reason agencies tolerate the pricing. Native authorization, CRM actions and calendar tools, Stripe usage rebilling on eligible plans, and snapshots that clone a prepared assistant into a new client account all shorten onboarding. The vendor reports 126,900 installs and more than 40 million AI conversations, figures that change and come from the vendor, but they indicate real adoption inside the HighLevel ecosystem.

## Four things that catch resellers

**Solo has no white label and no rebilling.** A $97 entry price looks like a cheap way to test the platform, but you cannot deliver a branded client experience or bill usage through it. Start the evaluation on Startup, or you will spend a month building on a plan you have to leave.

**Snapshots only affect new accounts.** The snapshot feature clones a prepared assistant into a fresh client account; it does not push updates to accounts already live. If you fix a prompt or a booking flow, you are editing each existing client by hand. Plan your change management around that.

**It is not a Synthflow migration tool.** Assistable's own documentation says it will not automatically import Synthflow agents or subscriptions. Every client's CRM actions, calendar behaviour, usage charges and permissions need validating one at a time before you move the rest.

**Assistable Direct's v3 Appointments API is not available yet.** The Direct route supports native contacts and conversations for non-HighLevel clients, but the current v3 Appointments resource remains HighLevel-scoped. If your offer depends on booking into a non-HighLevel calendar, test that specific path first.

Two other gaps are worth knowing before a client asks. The pricing pages checked in October 2026 did not display a trial length, and no refund policy is recorded in the material available. The trust page links a data processing addendum and offers a security review through sales; SOC 2, HIPAA and ISO are not mentioned on the pages reviewed, which is an absence of information rather than proof either way.

## The alternatives, sorted by what you actually need

**Stay inside HighLevel.** HighLevel's native Voice AI handles inbound and outbound workflows, qualification and calendar booking inside the CRM, using LC Phone or Twilio numbers. Your team configures the agents. Confirm outbound eligibility, number setup, AI permissions and whether your plan includes agency rebilling controls.

**Build your own wrapper.** Retell AI has a documented native HighLevel connector that carries contacts, opportunities and custom field context into the call, with public API, webhook and usage pricing; the client portal, subscriptions and billing integration are yours to build. Vapi exposes configurable voice components with HighLevel contact, availability and booking tools in its docs, and suits a team with engineering time. ElevenLabs Agents builds agents in a dashboard or via API, with Twilio for inbound and outbound and connected tools for booking and system updates; confirm the HighLevel workflow, the client account model and who maintains it. My AI Front Desk bundles inbound reception, outbound sequences and real-time booking with its own CRM plus Zapier and API connections.

**Compress the per-minute cost.** Trillet runs Studio at **$99/month** with 3 workspaces as a hard cap and Agency at **$299** with unlimited workspaces. Studio includes 1,000 minutes, Agency 3,000, then **$0.12 per minute** covering platform, speech-to-text, LLM and TTS, with telephony separate from about $0.014 a minute in the US. It holds SOC 2 Type II and ISO 27001, with BAAs available on Agency and Enterprise after review. Stammer AI's Pro White Label is **$99/month** with 5 voice and 5 chat agents, extra agents at $10 each, no included minutes beyond a test credit, and voice billed by model from **$0.11 to $0.17 per minute**; whether telephony is included is not stated.

**One recent change to know about.** Synthflow kept its agency and white-label features but removed in-product reselling and Stripe subaccount rebilling on **15 September 2026**. If you were planning to run client billing inside Synthflow, that workflow now lives in an external system.

## Who CloseBot fits, and who it doesn't

CloseBot fits HighLevel and HubSpot agencies whose client work is message-based lead qualification and booking, where you want a branded sub-account view, per-client limits, and a markup you set yourself between the client wallet and your own. The 7-day Agency trial is long enough to put one real client through the wallet flow and see whether the rebilling behaves the way your invoicing does.

It does not fit voice-first offers. CloseBot's own material describes message-based agents and per-message billing; if your product is inbound phone reception, the voice platforms above are the ones to test, and the per-minute arithmetic in this article is the arithmetic that matters. It also does not fit agencies who want to buy capacity they are not yet selling, since message allowances and ceilings are the lever here rather than a large monthly platform fee.

## How to decide

- One business, one location, mostly SMS and chat: CloseBot Business, or HighLevel native if you never leave the CRM.
- A handful of resold clients, message-based delivery: CloseBot Agency, because the white label and client wallets are on that tier only.
- Ten or more clients on voice: Assistable Growth at **$450** for 10 subaccounts, or Agency at **$975** once you need unlimited accounts and 50 concurrent calls.
- Under 6,000 voice minutes a month: Trillet Studio at **$99** with 1,000 minutes included is cheaper than Assistable Startup, and the cap is a hard one you will hit.
- Compliance paperwork on the table: Trillet, on the strength of SOC 2 Type II and ISO 27001 with BAAs available on the upper tiers.

Two things to confirm before you pay. First, how many subaccounts or workspaces the tier includes and what happens at the cap, because a hard cap and an upgrade path are different problems. Second, whether the quoted rate includes the model and the phone line: Assistable's $0.07 does not, Trillet's $0.12 includes speech-to-text, LLM and TTS but not telephony, and Stammer does not state it. Get that in writing, then set your client markup against the all-in number rather than the headline.

👉 [Check CloseBot's current plans and per-message rates before you quote your next client](https://app.closebot.com/a?fpr=li87)
