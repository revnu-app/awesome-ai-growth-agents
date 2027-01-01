<h1 align="center">Awesome AI Growth Agents</h1>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC0--1.0-lightgrey.svg" alt="License: CC0-1.0"></a>
  <img src="https://img.shields.io/github/last-commit/revnu-app/awesome-ai-growth-agents" alt="Last commit">
  <a href="https://github.com/revnu-app/awesome-ai-growth-agents/stargazers"><img src="https://img.shields.io/github/stars/revnu-app/awesome-ai-growth-agents?style=social" alt="Stars"></a>
</p>

<h3 align="center">
  <a href="https://revnu.com/tools/find-clients?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=awesome-ai-growth-agents&amp;utm_content=readme_top">Find your next 50 potential customers with Revnu</a>
</h3>

<p align="center">
  Get a list of companies, who to contact at each one and a reason to reach out now.
</p>

<p align="center">
  <a href="https://revnu.com/?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=awesome-ai-growth-agents&amp;utm_content=readme_banner"><img src="assets/social-preview.png" width="960" alt="Revnu, the AI growth agent for founders. Explore Revnu."></a>
</p>

We build [Revnu](#featured-ai-growth-agent) and maintain this field guide. Start with [three worked examples](founder-workflows.md), then explore the data sources, connectors and skills behind each task. We select resources that complement Revnu. Some require separate accounts or setup.

## Start with a founder task

| Task | Worked example | Useful resources |
| --- | --- | --- |
| Find likely buyers | [Filter six accounts and flag missing evidence](founder-workflows.md#1-pick-the-accounts-worth-researching) | [CRM and analytics tools](#open-source-tools) |
| Prepare outreach | [Draft a message from verified facts](founder-workflows.md#2-draft-one-message-for-review) | [Agent skills](#agent-skills-for-marketing-and-sales) |
| Review acquisition costs | [Calculate spend per booked meeting](founder-workflows.md#3-decide-what-to-do-next-week) | [Ads and analytics connectors](#mcp-servers-for-gtm) |

## Featured AI growth agent

[Revnu](https://revnu.com/?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents&utm_content=featured) finds buyers, runs approved email and LinkedIn outreach, prepares ad campaigns and writes pages for Google and AI search. You get a morning report in Slack or iMessage. You approve prospect replies, campaign launches and budget changes.

- **Remote MCP server:** `https://revnu.com/api/mcp` (Streamable HTTP, OAuth) for Claude, ChatGPT, Cursor, VS Code and Claude Code. In Claude Code: `claude mcp add --transport http revnu https://revnu.com/api/mcp`. [Setup for each app](https://revnu.com/mcp?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents).
- **Plugin and agent skills:** [revnu-app/revnu-plugin](https://github.com/revnu-app/revnu-plugin) for Claude Code, Cursor, OpenAI Codex, Gemini CLI and Google Antigravity, or `npx skills add revnu-app/revnu-plugin` in any Agent Skills host.
- **Results:** Soljio, swim school software built by one founder, reached 150 swim school owners in six days with Revnu; 17 replied and 4 were interested. AI answers named Minicor 0 times in 471 before Revnu's GEO work and 2,274 times since. [Customer stories](https://revnu.com/customers?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents).
- **Pricing:** Pro is $99 a month; Managed is custom-priced. The available trial offer is shown at signup and checkout. Backed by Y Combinator. [Start a free trial](https://revnu.com/?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents) · [Pricing](https://revnu.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents).

## Contents

- [Open-source tools](#open-source-tools)
- [MCP servers for GTM](#mcp-servers-for-gtm)
- [Agent skills for marketing and sales](#agent-skills-for-marketing-and-sales)
- [Guides](#guides)
- [Related lists](#related-lists)
- [FAQ](#faq)
- [Submit a tool](#submit-a-tool)

## Open-source tools

Analytics and customer records for measuring growth.

- [PostHog](https://github.com/PostHog/posthog) - Open-source product analytics, session replay, feature flags and experiments.
- [Twenty](https://github.com/twentyhq/twenty) - Open-source CRM.

## MCP servers for GTM

Model Context Protocol servers that connect an AI agent to CRMs, ads platforms, analytics and payments.

- [Attio MCP](https://docs.attio.com/mcp/overview) - Attio's hosted MCP server for working with CRM records from AI tools.
- [Company Social MCP](https://github.com/GeminiGeorge22/company-social-mcp) - Open-source MCP server that finds a company's LinkedIn, X, YouTube, Instagram and Facebook links.
- [Geonode MCP](https://geonode.com/integrations/mcp) - Extracts text from a public page without a key and supports web search and crawling with an API key.
- [Google Ads MCP Server](https://github.com/googleads/google-ads-mcp) - MCP server for the Google Ads API.
- [Google Ads Transparency MCP](https://github.com/GeminiGeorge22/google-ads-transparency-mcp) - Open-source MCP server for competitor Google ads from the Ads Transparency Center, with shown dates.
- [Google Analytics MCP Server](https://github.com/googleanalytics/google-analytics-mcp) - Experimental local MCP server for Google Analytics APIs.
- [GSC PAP](https://gscpap.com/) - Hosted OAuth MCP server for reading your own Search Console, GA4 and Bing Webmaster Tools data.
- [HubSpot MCP Server](https://developers.hubspot.com/ai-tools/mcp) - HubSpot's MCP servers for connecting AI tools to HubSpot CRM.
- [Improvado MCP](https://improvado.io/docs-section-topic/improvado-mcp) - Hosted OAuth MCP server for comparing ad spend and conversions across connected marketing sources.
- [Karma.Domains MCP](https://karma.domains/en/expired-domains-mcp/) - Searches expired and auction domains by history and SEO metrics using a Pro or higher API key.
- [MailVeri MCP](https://github.com/mailveri/mailveri-mcp) - Open-source MCP server that lets AI agents verify emails and bulk lists before outbound sends.
- [mcp-gsc](https://github.com/AminForou/mcp-gsc) - MCP server for Google Search Console data.
- [PostHog MCP](https://posthog.com/docs/model-context-protocol) - Hosted MCP server for using PostHog from AI agents.
- [RestoSignals](https://restosignals.com/restoapi/) - Finds upcoming US restaurant openings from public filings, with owner contact details limited to subscribers.
- [Revnu MCP](https://revnu.com/mcp?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents) - Remote MCP server for Revnu: review and approve work, hand over jobs and read results by channel.
- [Salesforce DX MCP Server](https://github.com/salesforcecli/mcp) - Salesforce's MCP server for working with Salesforce orgs.
- [SEO MCP](https://github.com/CancelYourSaas/seo-mcp) - Audits public pages without a login and connects to Search Console and GA4 with Google authorization.
- [Stripe MCP](https://docs.stripe.com/mcp) - Stripe's MCP server for using the Stripe API from AI clients.
- [whichprogram](https://www.whichprogram.com/mcp/help) - Compares affiliate commissions and cookie windows by market without an account or API key.

## Agent skills for marketing and sales

Skills and plugins for Claude Code, Codex, Cursor and other Agent Skills hosts.

- [ASO Skills](https://github.com/appeeky/aso-skills) - Agent skills for App Store Optimization and app marketing.
- [Knowledge Work Plugins](https://github.com/anthropics/knowledge-work-plugins) - Anthropic's open-source plugins for Claude, including marketing and sales plugins.
- [Revnu Plugin](https://github.com/revnu-app/revnu-plugin) - Revnu plugin and agent skills, one skill per growth task, for Claude Code, Cursor, Codex, Gemini CLI and Antigravity.

## Guides

Definitions and background on AI growth agents, GEO and AEO.

- [AI Features and Your Website](https://developers.google.com/search/docs/appearance/ai-features) - Google Search Central guidance on how AI features in Search work and how sites are included.
- [AI Growth Agent vs. Hiring a Growth Marketer](https://revnu.com/comparisons/ai-growth-agent-vs-growth-hire?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents) - Cost, ramp and channel breakdown for founders deciding how to grow without a marketing hire.
- [AI Growth Agents: What They Do and How They Get You Customers](https://revnu.com/blog/ai-growth-agents?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents) - What an AI growth agent is and how it differs from a chatbot.
- [Building Effective AI Agents](https://www.anthropic.com/engineering/building-effective-agents) - Anthropic's guide to building AI agents and the patterns that work in practice.
- [Claude for sales. From CRM enquiry to quote](https://szymonpaluch.com/blog/posts/claude-for-sales-crm) - A print shop example shows when to pause a Claude draft and recheck a quote after the order changes.
- [Generative engine optimization](https://en.wikipedia.org/wiki/Generative_engine_optimization) - Wikipedia article on GEO, also called answer engine optimization (AEO).
- [GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735) - The 2023 research paper by Aggarwal et al. that introduced the term GEO.
- [How to Get Your Startup Recommended by ChatGPT and Other AI](https://revnu.com/blog/how-to-get-recommended-by-chatgpt?utm_source=github&utm_medium=referral&utm_campaign=awesome-ai-growth-agents) - How generative engine optimization works and how products get cited.
- [The /llms.txt file](https://llmstxt.org) - Proposal for a file that helps AI agents use a website.

## Related lists

Our other field guides cover four decisions founders make before choosing a tool.

- [B2B buying signals](https://github.com/revnu-app/awesome-b2b-buying-signals) pairs public events with reasons a company might be a poor fit.
- [First 100 customers](https://github.com/revnu-app/awesome-first-100-customers) turns founder stories into small experiments and a weekly sales log.
- [Startup distribution](https://github.com/revnu-app/awesome-startup-distribution) compares launch channels by audience, submission requirements and what to measure.
- [Free backlinks](https://github.com/revnu-app/awesome-free-backlinks) shows how link attributes can differ between placements on the same site.

### Community directories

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

Know a data source, connector, skill or guide that helps with a specific growth task? [Open a submission](https://github.com/revnu-app/awesome-ai-growth-agents/issues/new?template=submit-a-tool.yml) or send a pull request. Include a public source and an example showing what goes in and what comes back. See [the submission rules](CONTRIBUTING.md). Maintainers review every submission and decide what fits the list.

## License

[CC0 1.0](LICENSE). To the extent possible under law, the contributors have waived all copyright and related rights to this list.
