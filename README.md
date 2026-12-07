# Best MCP server for lead generation: which of the three jobs do you actually need, and what does 1M records cost? (full price tables)

Most teams end up needing three MCP servers, not one: a data server that returns contacts, an execution server that can actually send on LinkedIn or email, and a CRM server that writes activity back. Budget goes mostly to the data layer, and that layer has the most swap-in options.

treg.to is a gateway rather than a database. One key sits in front of 140+ providers and 4,300+ endpoints, including Hunter for work emails, Lusha for person enrichment, Apollo for contact search, PDL for profile and role history, LeadMagic for mobiles, and Crunchbase for funding data. Calls are billed at the provider's own rate, and treg states it adds no fee on top: provider rate plus $0.000 markup, with the company earning on vendor volume pricing instead of on you.

That shape matters for lead generation specifically. Contact data is the part of the stack you outgrow fastest, and a gateway lets you route a lookup to a second provider when the first returns a blank, without signing a new contract each time.

> **Quick pick:** if data is your bottleneck, start with the data layer. One treg.to key covers the enrichment endpoints of Hunter, Lusha, Apollo, PDL and LeadMagic, priced per call at the rate the catalog lists. 👉 [Open treg.to and see which endpoints one key covers](https://go.treg.to/frvps)

## What treg.to costs, and why there is no tier table

There are no tiers. treg.to sells access, not seats or credits of its own, so the usual "Starter / Pro / Business" comparison doesn't exist here. What you're buying is one credential that resolves to whichever provider endpoint your agent calls, with the provider's price attached to that call.

| What you get | What it covers | How it's charged |
| --- | --- | --- |
| One unified key | 140+ providers, 4,300+ endpoints, one credential instead of per-provider signups | Provider rate + $0.000 markup, per call |
| Server-side credential handling | Provider credentials injected server-side rather than stored on your machine | Included in the call price |
| Open-source client | Apache 2.0, catalog maintained in the open | Free |
| Agent setup | One command pasted into Claude Code, Codex or OpenClaw | Included |

For a lead-gen agent, the endpoints that matter most are the ones below. The rate next to each is the provider's own published price, as listed in the catalog.

| Job | Endpoint in the catalog | Listed rate |
| --- | --- | --- |
| Find and verify work email | Hunter | $34/mo |
| Deliverability check | Hunter | $34/mo |
| Person enrichment | Lusha | $49/mo |
| Contact search | Apollo | $59/seat |
| Profile and role history | PDL | Credit packs |
| Mobile and social lookup | LeadMagic | Credits |
| Funding and investors | Crunchbase | $99/mo |
| Knowledge graph lookup | Diffbot | $299/mo |

Read that table as a routing problem, not a shopping list. A team doing mostly work-email finding pays for Hunter-shaped calls and nothing else; a team doing enterprise account research adds Crunchbase and PDL. The bill follows usage, which is either the appeal or the risk depending on how disciplined your agent is. 👉 [Start with one treg.to key and meter calls per endpoint](https://go.treg.to/frvps)

## One server per job: who can actually send, and who can only read

LinkedIn execution is the clearest dividing line in this category, and it's where most "best of" lists blur products together. Only two servers here document LinkedIn sending: FirstTouch, with connection requests and messages, and Salesforge, with LinkedIn steps and replies. Amplemarket runs LinkedIn stages inside a sequence but doesn't state whether sending is automatic. Clay, Apollo, HubSpot and ZoomInfo don't document automated LinkedIn outreach at all.

| Server | Layer | LinkedIn send | Approval before send | Entry price |
| --- | --- | --- | --- | --- |
| FirstTouch | Execution | Connection requests and messages | On by default, configurable by action type | $99/sender/mo |
| Salesforge | Execution | LinkedIn steps and replies | Not stated | $40/mo billed annually; MCP needs the $80 Growth plan |
| Amplemarket | All-in-one | LinkedIn stages; auto-send not stated | A person reviews and activates the sequence | $600/mo on an annual Startup plan |
| Clay | Data and workflow | None documented | Reps approve reply drafts in Slack | Free plan; Launch $167/mo billed annually ($185 monthly) |
| Apollo | Data plus email | Manual tasks a rep completes | Per-action setting in the AI client | Free plan; $49/seat/mo billed annually ($65 monthly) |
| ZoomInfo GTM.AI | Data | No | Not applicable | Your ZoomInfo plan and credits apply |
| HubSpot MCP | CRM | No | Not applicable | No separate fee stated |

If your goal is "agent finds leads and messages them," the data server will not get you there no matter how good the data is. You need an execution layer with approval controls, and you need to accept that the execution layer is the expensive part per seat.

## The 1M-records-a-month arithmetic nobody publishes

Vendor pages quote subscription prices. They rarely quote what a million records costs, and the gap between providers is wide enough to change which one you pick. The numbers below were read from vendor pricing pages in September 2026.

| Provider | What you buy | Cost at 1M records/month |
| --- | --- | --- |
| Hunter | Search credits | $6,900 one-time for 1M Search credits, valid 12 months |
| LeadOcean | Agency plan | $497/mo flat, fair use applies |
| Apollo | Seats | About $24,750/mo billed monthly, $19,600/mo billed yearly |
| ZoomInfo | Credits | No public 1M price; the slider stops at 100,000 credits for $25,000 |
| FullEnrich | Credits | No public 1M price; top monthly tier is 100,000 credits for $3,500 |
| Lusha | Credits | No public 1M price; top public tier is 10,000 credits/month |

The Apollo figure is seat arithmetic, not a quote: Basic gives 2,500 credits per seat per month, so a million lookups implies hundreds of seats. That's the structural weakness of per-seat data pricing at volume, and it's why a per-call model looks cheap by comparison for agent workloads.

Hunter is the only provider on this list with a public million-record price, and $6,900 for 12 months of validity is the number to beat if email finding is all you need. Note the trade-off: you're buying one source, so a miss stays a miss.

## Four quota traps that only show up in the docs

**FullEnrich previews ten rows for free.** A search through its MCP server returns a free preview of the first 10 results plus a total count. Exporting costs 0.25 credits per contact or company, so pulling a 1,000-row list out of a preview costs 250 credits before you've enriched anything.

**FirstTouch pools credits across the workspace.** $99 per sender per month includes 500 credits per sender, shared across the workspace. Extra credits are 2 cents each in 500-credit packs, and there's no automatic overage billing, so you stop rather than overspend. Connection requests and messages don't consume credits. Social signals do: each captured like or comment costs 1 credit, engagement is pulled daily, and new activity can take more than 24 hours to appear. Send Message requires a first-degree connection.

**SyncGTM prices the same thing twice on one page.** Its comparison table lists mobile at 10 credits; the plan card on the same page says 12. Ask which applies before you build a budget around either.

**Clay's MCP spends the same credits as the web app.** No MCP surcharge, and 500 credits land on first connect, which is enough to test a workflow but not to run one.

## Who reviews outreach before it sends

Approval defaults are the difference between an agent that drafts and an agent that damages your account.

FirstTouch ships with human-in-the-loop approval on by default, configurable by action type: Dynamic Actions require approval unless a customer explicitly opts out, Flow steps carry their own settings, and inbox replies are authorized by exact text. Approval tasks appear in FirstTouch and reach mapped members as Slack direct messages once Slack is connected. The company holds SOC 2 Type II and states that 200+ connected teams have run with zero account restrictions or bans, which is a vendor claim rather than an audited figure.

Elsewhere: Clay reps approve reply drafts in Slack. Apollo uses a per-action setting in your AI client, with one-off emails needing confirmation. Amplemarket has a person review and activate the sequence inside the product. Salesforge doesn't state its review model.

There's a reason to weight this heavily. In a survey of 50 senior GTM leaders discussed on ZoomInfo's own Revenue Architects podcast, 52% were undecided about querying GTM data through MCP and only 16% said it actually worked for them. The hesitation was about trusting the data an agent retrieves, not about the protocol.

## Who shouldn't buy a gateway

**Teams that only need work emails in bulk.** Hunter's $6,900 for a million credits over 12 months is a single line item you can budget for. A per-call gateway is more flexible and less predictable, and flexibility has no value if your use case never changes.

**Teams already under a ZoomInfo contract.** Its server is read-only and entitlement-aware, returning only data your package already licenses. Adding a second data source on top means paying twice for overlapping coverage.

**Teams whose problem is sending, not finding.** If your list is fine and your reply rate isn't, no data layer fixes that. Buy the execution server with the approval controls and keep the data contract you have.

**Anyone who wants a scheduled pipeline running unattended.** Most servers here are documented as interactive tools used inside a conversation. Triggered or scheduled runs are rarely documented; get that in writing before you depend on it.

## FAQ

**How many MCP servers does a lead-gen stack need?** Three at most: data, execution, CRM write-back. Some collapse two of them. HubSpot's server charges no separate fee if you're already on HubSpot.

**Will an MCP agent get my LinkedIn account restricted?** Only two servers document LinkedIn sending, and only one documents approvals on by default. Anything else is reading data or handing a task to a human, which carries no sending risk because nothing is sent.

**Do MCP calls burn credits twice?** Not for Clay, which uses the same credit pool with no surcharge. ZoomInfo's Records Under Management is designed to stop repeat charges across surfaces. FullEnrich charges 0 credits for a miss or a landline, which makes failed lookups cheap.

**What happens to a lookup that finds nothing?** Depends entirely on the provider's metering. FullEnrich doesn't charge for misses; most subscription models charge you whether the record exists or not. That single difference changes the real cost of a noisy list more than the headline price does.

## How to decide

If your agent needs to find and verify contacts across more than one source, start with the data layer and route calls per endpoint instead of committing to one vendor's seat model. 👉 [Open treg.to and price your first 1,000 lookups](https://go.treg.to/frvps)

If your agent needs to send on LinkedIn, buy the execution server first and treat data as the second purchase.

Two things to confirm before you pay anyone: the billing cycle and what the renewal price is, since annual pricing is quoted far more often than renewal pricing; and how non-matches and overages are metered, because that's where the difference between a $497 flat plan and a per-seat quote actually shows up.
