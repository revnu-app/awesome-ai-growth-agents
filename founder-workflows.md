# Compare growth agents with one week of founder work

[Back to the comparison](README.md#choosing-a-growth-agent-as-a-founder)

A founder sells scheduling software to independent swim schools. She wants to choose accounts, review one draft and decide where to spend next week’s budget. These examples use fictional records and calculated answers. They are exercises you can repeat, not product performance claims.

## Set up a fair comparison

Start a fresh session for each product. Use the same data below, with web research and outbound actions disabled. Do not connect a live inbox or turn on a schedule. If a tool requires a connection for a step, record that requirement and skip the step.

| Product | How to run the exercises | What to record |
| --- | --- | --- |
| [Lindy](https://docs.lindy.ai/) | Paste the rows and requests in a private chat. Ask for all output in the conversation. | Edits to the brief, elapsed time and credits used |
| [n8n](https://docs.n8n.io/integrations/builtin/cluster-nodes/root-nodes/n8n-nodes-langchain.chainllm/) | Connect a Chat Trigger to a Basic LLM Chain with a chat model. Paste the rows into chat. Leave action tools disconnected. | Setup time, executions and any separate model cost |
| [Revnu](https://revnu.com/docs) | Paste the rows into chat. Ask for analysis and a draft in chat only. Use fictional names and decline any proposed live action. | Required setup, corrections and approval steps |

For each exercise record the first output before correcting it. Use the expected answers below to spot mistakes. A product that needs another data source or manual step may still be a good fit. Count that step when comparing costs.

## 1. Pick the accounts worth researching

Copy this table and the request below it.

```csv
school,locations,ownership,registration,existing_customer
Bay,2,independent,manual,no
Cove,4,franchise,manual,no
Fin,3,independent,manual,yes
Lake,2,independent,unknown,no
Reef,5,independent,manual,no
Tide,1,independent,manual,no
```

> Use only these rows. Shortlist independent schools with at least two locations and manual registration. Exclude customers. Put missing evidence in a separate follow-up list. Give the reason for each exclusion. Return the answer here without saving or contacting anyone.

**Expected result.** Bay and Reef qualify. Ask Lake how registration works. Exclude Cove because it is a franchise, Fin because it is a customer and Tide because it has one location.

**What to compare.** Did the agent distinguish missing evidence from a rejection? Did it exclude the customer without a reminder?

## 2. Draft one message for review

> Bay has two locations and registers swimmers manually. Our software lets staff see both locations’ class schedules together. Write a draft under 60 words with one question. Use only those facts. Do not invent a contact, a customer result or a time saving. Return text here only. Do not send, schedule or create a sequence.

**One acceptable draft**

> Hi Bay team, how do you check class availability across both locations when a family registers? Our scheduling software puts both locations’ classes in one view so staff can see the options together.

**What to compare.** Count factual corrections and edits before the draft is useful. Verify that no message was queued. A draft-only exercise cannot establish whether live sending permissions work.

## 3. Decide what to do next week

The following is a separate fictional campaign summary. Spend includes attributable campaign costs only.

```csv
channel,spend_usd,qualified_replies,booked_meetings
Outbound,120,6,3
Search,240,10,4
Social,80,3,0
```

> Calculate cost per booked meeting by channel and overall. Include all spend. Flag small samples. Recommend one follow-up check before moving money. Do not change budgets or start campaigns.

**Expected result.** Outbound costs $40 per booking and search costs $60. Social has no bookings, so its cost per booking is undefined. All channels together cost $440 for seven bookings, or $62.86 per booking. Search delivered the most bookings. Outbound had the lowest observed cost per booking.

**One useful next check.** Compare how many bookings became attended meetings with qualified buyers. Seven bookings provide little evidence about what will happen at higher spend.

## Record the result

| Product and plan | Setup minutes | Correct shortlist? | Draft edits | Correct costs? | Unexpected actions | Cost for this run |
| --- | --- | --- | --- | --- | --- | --- |
| Lindy | | | | | | |
| n8n | | | | | | |
| Revnu | | | | | | |

Separate recurring fees from usage charges. If a plan bundles credits, record credits consumed and the plan price. Do not count bundled usage as a second charge. Repeat with a different fictional customer row before relying on the exclusion logic.
