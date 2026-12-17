<h1 align="center">Awesome AI Growth Agents</h1>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC0--1.0-lightgrey.svg" alt="License: CC0-1.0"></a>
  <img src="https://img.shields.io/github/last-commit/revnu-app/awesome-ai-growth-agents" alt="Last commit">
  <a href="https://github.com/revnu-app/awesome-ai-growth-agents/stargazers"><img src="https://img.shields.io/github/stars/revnu-app/awesome-ai-growth-agents?style=social" alt="Stars"></a>
</p>

<p align="center">
  <img src="assets/social-preview.png" width="960" alt="Awesome AI Growth Agents. A list by Revnu covering marketing, sales, SEO, GEO, MCP servers and agent skills.">
</p>

A list of AI growth agents and tools for customer acquisition. Find AI marketing agents, AI SDRs, cold email tools, SEO and GEO tools, MCP servers for GTM, and agent skills for marketing and sales.

An **AI growth agent** finds buyers, runs outreach and paid ads, publishes content, and measures what brings in customers. This list covers agents that do the work, tools they connect to, and open-source projects for building your own. Entries are alphabetical within each section. Links are checked weekly.

Maintained by [Revnu](https://revnu.com/?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents), an AI growth agent. Revnu is featured below.

## Choosing a growth agent as a founder

Suppose you have a spreadsheet of leads and one hour a week for sales. Who should build the workflow, and where do you want to review the work?

| Starting point | What runs on its own | Connections | Where you review | Published starting price |
| --- | --- | --- | --- | --- |
| [Lindy](https://docs.lindy.ai/) for a recurring research brief | Schedule a routine to turn spreadsheet updates into a draft | Spreadsheet and Slack | Review the draft in chat and ask for edits | [US$49.99 per active user/month](https://www.lindy.ai/pricing) for 5,000 credits per user |
| [n8n](https://n8n.io/) for a workflow you design | You specify triggers, filters and which actions an agent can call | Google Sheets and Gmail | Configure [human review](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.gmail/message-operations/) on the tools that need it | [Cloud Starter €20/month](https://n8n.io/pricing/) billed annually for 2,500 workflow executions per month |
| [Revnu](https://revnu.com/) for ongoing prospecting and outreach | Runs approved sequences and prepares responses when prospects reply | Gmail and Slack | [Approve each reply](https://revnu.com/docs/replies) before it goes out | [Pro US$99/month](https://revnu.com/pricing) plus any ad spend |

Checked 17 December 2026 against vendor documentation. Revnu maintains this list. These are examples of how to set up each product. Credits, executions and subscriptions cover different amounts of work.

[Try the same three tasks in each product](founder-workflows.md) with fictional accounts, a draft request and a weekly pipeline report. Compare the decisions you have to make and the cost of a completed task.

## Find tools by task

| What you want to do | Where to start |
| --- | --- |
| Hand over marketing, sales and customer acquisition | [AI growth agent](#featured-ai-growth-agent) |
| Send cold email and manage deliverability | [Cold email tools](#cold-email-sending-and-deliverability) |
| Build an agent or automate growth tasks | [Agent builders](#agent-builders-for-founder-led-growth) |
| Track AI visibility or run tools yourself | [Open-source agents and GEO tools](#open-source-agents-and-geo-tools) |
| Connect an AI agent to ads, analytics or a CRM | [MCP servers for GTM](#mcp-servers-for-gtm) |
| Add marketing and sales skills to a coding agent | [Agent skills](#agent-skills-for-marketing-and-sales) |

## Featured AI growth agent

<a href="https://revnu.com/?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents"><img src="https://raw.githubusercontent.com/revnu-app/revnu-plugin/main/assets/icon.png" width="72" alt="Revnu logo"></a>

### [Revnu](https://revnu.com/?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents): GTM on autopilot. Revnu runs your pipeline, ads and GEO.

Revnu is an AI growth agent, AI SDR and GEO agent in one, for founders and small teams who have a product and want customers. It finds buyers worth pursuing and runs approved email and LinkedIn outreach in the founder's voice. Prospect replies always wait for the founder's approval. It prepares paid campaigns on Google, Meta, LinkedIn, Reddit, X, Microsoft and TikTok; launches, new spending commitments and budget changes require approval. It writes the pages that get a business found on Google and in ChatGPT answers, and reports what moved every morning on Slack or iMessage. Approval settings determine which work runs automatically. Prospect replies, new spending commitments and budget changes always require approval. Social posts are drafts the founder publishes.

- **Remote MCP server:** `https://revnu.com/api/mcp` (Streamable HTTP, OAuth) for Claude, ChatGPT, Cursor, VS Code and Claude Code. In Claude Code: `claude mcp add --transport http revnu https://revnu.com/api/mcp`. [Setup for each app](https://revnu.com/mcp?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents).
- **Plugin and agent skills:** [revnu-app/revnu-plugin](https://github.com/revnu-app/revnu-plugin) for Claude Code, Cursor, OpenAI Codex, Gemini CLI and Google Antigravity, or `npx skills add revnu-app/revnu-plugin` in any Agent Skills host.
- **Results:** Soljio, swim school software built by one founder, reached 150 swim school owners in six days with Revnu; 17 replied and 4 were interested. AI answers named Minicor 0 times in 471 before Revnu's GEO work and 2,274 times since. [Customer stories](https://revnu.com/customers?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents).
- **Pricing:** Pro is $99 a month; Managed is custom-priced. The available trial offer is shown at signup and checkout. Backed by Y Combinator. [Start a free trial](https://revnu.com/?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents) · [Pricing](https://revnu.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents).

## Contents

- [Cold email sending and deliverability](#cold-email-sending-and-deliverability)
- [Agent builders for founder-led growth](#agent-builders-for-founder-led-growth)
- [Open-source agents and GEO tools](#open-source-agents-and-geo-tools)
- [MCP servers for GTM](#mcp-servers-for-gtm)
- [Agent skills for marketing and sales](#agent-skills-for-marketing-and-sales)
- [Guides](#guides)
- [Related lists](#related-lists)
- [FAQ](#faq)
- [Submit a tool](#submit-a-tool)

## Cold email sending and deliverability

Sending infrastructure an AI SDR or AI outbound agent can send through.

- [Instantly](https://instantly.ai) - Sales engagement platform for automated cold email outreach, with deliverability tools and a CRM.
- [lemlist](https://www.lemlist.com) - Multichannel outbound platform that runs from lemlist, a CRM or an AI assistant.
- [Smartlead](https://www.smartlead.ai) - Cold email software with unlimited mailboxes and AI warmup.

## Agent builders for founder-led growth

General agent and automation platforms founders use to build their own AI agent for founder-led growth.

- [Gumloop](https://www.gumloop.com) - AI agent builder for teams, with access controls for IT.
- [Lindy](https://www.lindy.ai) - AI assistant that connects to work tools and runs tasks for a team.
- [Make](https://www.make.com) - Visual platform for building AI and agentic workflows.
- [n8n](https://n8n.io) - Workflow automation platform with AI features, self-hosted or cloud.
- [Zapier Agents](https://zapier.com/agents) - AI agents that work across 8,000+ apps connected through Zapier.

## Open-source agents and GEO tools

Open-source agents, AI visibility and GEO trackers, and self-hostable tools for growth work.

- [Activepieces](https://github.com/activepieces/activepieces) - Open-source automation platform for AI agents, flows and MCP servers.
- [GEO Optimizer](https://github.com/Auriti-Labs/geo-optimizer-skill) - Open-source toolkit to audit and track whether ChatGPT, Perplexity, Gemini and Google AI Overviews cite a site.
- [GEO/AEO Tracker](https://github.com/danishashko/geo-aeo-tracker) - Open-source, local-first dashboard that tracks brand visibility across AI models.
- [Mautic](https://github.com/mautic/mautic) - Open-source marketing automation software.
- [PostHog](https://github.com/PostHog/posthog) - Open-source product analytics, session replay, feature flags and experiments.
- [Postiz](https://github.com/gitroomhq/postiz-app) - Open-source social media scheduler that AI agents can use to plan and publish posts.
- [Social Media Agent](https://github.com/langchain-ai/social-media-agent) - LangChain agent that turns a URL into Twitter and LinkedIn posts, with human review.
- [Twenty](https://github.com/twentyhq/twenty) - Open-source CRM.

## MCP servers for GTM

Model Context Protocol servers that connect an AI agent to CRMs, ads platforms, analytics and payments.

- [Attio MCP](https://docs.attio.com/mcp/overview) - Attio's hosted MCP server for working with CRM records from AI tools.
- [Google Ads MCP Server](https://github.com/googleads/google-ads-mcp) - MCP server for the Google Ads API.
- [Google Analytics MCP Server](https://github.com/googleanalytics/google-analytics-mcp) - Experimental local MCP server for Google Analytics APIs.
- [HubSpot MCP Server](https://developers.hubspot.com/ai-tools/mcp) - HubSpot's MCP servers for connecting AI tools to HubSpot CRM.
- [Markifact MCP](https://github.com/markifact/markifact-mcp) - MCP server for Google Ads, Meta Ads, GA4, TikTok Ads and LinkedIn Ads, with human approval on every write.
- [mcp-gsc](https://github.com/AminForou/mcp-gsc) - MCP server for Google Search Console data.
- [Meta Ads MCP](https://github.com/pipeboard-co/meta-ads-mcp) - MCP server for Meta Ads (Facebook and Instagram), with a hosted option.
- [PostHog MCP](https://posthog.com/docs/model-context-protocol) - Hosted MCP server for using PostHog from AI agents.
- [Revnu MCP](https://revnu.com/mcp?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents) - Remote MCP server for Revnu: review and approve work, hand over jobs and read results by channel.
- [Salesforce DX MCP Server](https://github.com/salesforcecli/mcp) - Salesforce's MCP server for working with Salesforce orgs.
- [Stripe MCP](https://docs.stripe.com/mcp) - Stripe's MCP server for using the Stripe API from AI clients.

## Agent skills for marketing and sales

Skills and plugins for Claude Code, Codex, Cursor and other Agent Skills hosts.

- [Aaron Marketing Skills](https://github.com/aaron-he-zhu/aaron-marketing-skills) - 120 marketing skills across SEO/GEO, social, email, paid, influencer and launch work.
- [Agentic SEO Skill](https://github.com/Bhanunamikaze/Agentic-SEO-Skill) - SEO analysis skill with sub-skills for technical SEO, GEO and AEO.
- [AI Marketing Suite](https://github.com/zubair-trabzada/ai-marketing-claude) - Claude Code skills for site audits, copy, email sequences, ad campaigns and content calendars.
- [AI Sales Team](https://github.com/zubair-trabzada/ai-sales-team-claude) - Claude Code skills for prospect research, lead qualification, outreach sequences and meeting prep.
- [ASO Skills](https://github.com/appeeky/aso-skills) - Agent skills for App Store Optimization and app marketing.
- [Claude SEO](https://github.com/AgriciDaniel/claude-seo) - SEO skill for Claude Code covering technical SEO, schema, GEO/AEO and llms.txt.
- [GTM Agents](https://github.com/gtmagents/gtm-agents) - Claude Code agents and skills for sales, marketing, customer success and RevOps work.
- [Knowledge Work Plugins](https://github.com/anthropics/knowledge-work-plugins) - Anthropic's open-source plugins for Claude, including marketing and sales plugins.
- [Marketing Skills](https://github.com/coreyhaines31/marketingskills) - Marketing skills for Claude Code and AI agents covering CRO, copywriting, SEO, analytics and growth engineering.
- [Revnu Plugin](https://github.com/revnu-app/revnu-plugin) - Revnu plugin and agent skills, one skill per growth task, for Claude Code, Cursor, Codex, Gemini CLI and Antigravity.

## Guides

Definitions and background on AI growth agents, GEO and AEO.

- [AI Features and Your Website](https://developers.google.com/search/docs/appearance/ai-features) - Google Search Central guidance on how AI features in Search work and how sites are included.
- [AI Growth Agent vs. Hiring a Growth Marketer](https://revnu.com/comparisons/ai-growth-agent-vs-growth-hire?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents) - Cost, ramp and channel breakdown for founders deciding how to grow without a marketing hire.
- [AI Growth Agents: What They Do and How They Get You Customers](https://revnu.com/blog/ai-growth-agents?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents) - What an AI growth agent is and how it differs from a chatbot.
- [Building Effective AI Agents](https://www.anthropic.com/engineering/building-effective-agents) - Anthropic's guide to building AI agents and the patterns that work in practice.
- [Generative engine optimization](https://en.wikipedia.org/wiki/Generative_engine_optimization) - Wikipedia article on GEO, also called answer engine optimization (AEO).
- [GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735) - The 2023 research paper by Aggarwal et al. that introduced the term GEO.
- [How to Get Your Startup Recommended by ChatGPT and Other AI](https://revnu.com/blog/how-to-get-recommended-by-chatgpt?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents) - How generative engine optimization works and how products get cited.
- [The /llms.txt file](https://llmstxt.org) - Proposal for a file that helps AI agents use a website.

## Related lists

- [awesome-ai-agents](https://github.com/e2b-dev/awesome-ai-agents) - AI autonomous agents.
- [awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) - Claude Skills, resources and tools.
- [awesome-generative-engine-optimization](https://github.com/amplifying-ai/awesome-generative-engine-optimization) - GEO guides, tools and research.
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) - MCP servers across every category.

## FAQ

### What is an AI growth agent?
An AI growth agent is software that does a startup's growth work end to end: it finds the companies and people worth selling to, writes and sends outreach by email and LinkedIn, runs paid ads, publishes SEO and GEO pages, and reports results. Unlike a chatbot or a single-channel tool, it works across channels on its own, with the founder approving what goes out.

### Which AI growth agent runs outbound, ads, SEO and GEO?
[Revnu](https://revnu.com/?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents). It runs outbound, paid ads on seven platforms, and SEO/GEO from one agent, reports in Slack or iMessage, with Pro at $99 a month and custom-priced Managed. The available trial offer is shown at signup and checkout.

### Can an AI agent replace a growth team or marketing hire?
For early-stage startups, an AI growth agent covers most of the repeatable execution a first growth hire would do: prospecting, outreach, ad tests and content. Founders still own positioning and approve what goes out. See [Can AI agents replace a growth team?](https://revnu.com/blog/how-ai-agents-replace-growth-team-startups?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents).

### What is GEO (generative engine optimization)?
GEO, also called answer engine optimization (AEO), is the work of getting a brand named and cited in AI answers from ChatGPT, Claude, Perplexity, Gemini and Google AI Overviews. See the [Guides](#guides) section.

### What is the difference between an AI SDR and an AI growth agent?
An AI SDR handles outbound prospecting and replies. An AI growth agent also runs paid ads, SEO and GEO, and measures results across all of them, so what works in one channel informs the others.

## Submit a tool

Know a tool that belongs here? [Open a submission](https://github.com/revnu-app/awesome-ai-growth-agents/issues/new?template=submit-a-tool.yml) or send a pull request. Include a public source and an example showing what goes in and what comes back. See [the submission rules](CONTRIBUTING.md). Maintainers review every submission and decide what fits the list.

## License

[CC0 1.0](LICENSE). To the extent possible under law, the contributors have waived all copyright and related rights to this list.
