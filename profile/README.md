<p align="center">
  <img src="open-source-banner.png" alt="looot. Open source for the agent stack. 40+ open-source projects." width="100%">
</p>

<h1 align="center">Open source for the agent stack</h1>

<p align="center">
  <a href="https://loootai.github.io/showcase/">Explore the showcase</a> · <a href="https://github.com/loootai/looot">Build a connector</a> · <a href="https://docs.looot.ai">Read the docs</a> · <a href="https://www.linkedin.com/company/looot/">Follow us on LinkedIn</a>
</p>

## Our vision

Our vision is to build the largest open-source collection of SaaS alternatives for AI agents. Today there are **40+ open-source projects**, from enrichment tables and CRM to SEO and buying signals.

We want to open source the building blocks underneath those apps, too. That means the connector format, the tools agents call, and the harness that runs their workflows. The hosted looot router gives those apps one API key and one prepaid wallet for data calls across the largest data provider catalog for agents, with **330+ providers**.

Anyone can fork a project, edit it, or build on top of it under its license. Self-hostable apps can run on your own infrastructure. Follow each repo's setup guide for its runtime, database, and API requirements.

## Open-source SaaS alternatives

<img src="saas-alternatives.png" alt="Clay: looot Tables; 6sense: looot Intent; MadKudu: looot Score; RB2B: looot Reveal; BuiltWith: looot Techstack; Wappalyzer: looot Techstack; TheirStack: looot Signals; Harmonic: looot Signals; Ocean.io: looot Lookalike; Foreplay: looot Ads; ReviewTrackers: looot Reviews; Klue: looot Battlecards; Crayon: looot Battlecards; Brand24: looot Mentions; Mention: looot Mentions; Gojiberry: looot Warm Leads." width="100%">

| Project | What you can build |
| --- | --- |
| [Tables](https://github.com/loootai/looot-tables) | An enrichment spreadsheet that can find work emails, fill company data, and track spend per sheet. |
| [CRM](https://github.com/loootai/looot-crm) | A pipeline that keeps companies, people, and buying signals together. |
| [SEO](https://github.com/loootai/looot-seo) | A self-hosted workspace for keyword research, rank tracking, and backlinks. |
| [Intent](https://github.com/loootai/looot-intent) | A ranked account list with the evidence behind each score. |
| [Signals](https://github.com/loootai/looot-signals) | A feed of hiring, funding, and leadership changes with sources. |
| [Lookalike](https://github.com/loootai/looot-lookalike) | A company search that starts with your best accounts and explains each match. |
| [Reviews](https://github.com/loootai/looot-reviews) | A workspace that groups reviews by theme and tracks ratings over time. |
| [Monitor](https://github.com/loootai/looot-monitor) | An inbox for mentions, page changes, and other alerts. |
| [Score](https://github.com/loootai/looot-score) | Score leads against your ideal customer profile. |
| [Reveal](https://github.com/loootai/looot-reveal) | Identify companies visiting your site. |
| [Techstack](https://github.com/loootai/looot-techstack) | Look up the tools a company uses. |
| [Ads](https://github.com/loootai/looot-ads) | Browse ad libraries in one workspace. |
| [Battlecards](https://github.com/loootai/looot-battlecards) | Build battlecards with dated sources. |
| [Mentions](https://github.com/loootai/looot-mentions) | Track keyword mentions across news and social. |
| [Warm Leads](https://github.com/loootai/looot-warm-leads) | Find and verify leads with a reason to reach out. |

## Build with looot

Run the included [open-source connectors](https://github.com/loootai/looot) locally with your own provider keys.

| Start here | What you get |
| --- | --- |
| [Open connectors](https://github.com/loootai/looot) | The MIT-licensed JSON connector format and runner. Add a provider in one pull request. |
| [Eve](https://github.com/loootai/eve) | An open framework for building agents. |
| [MCP](https://github.com/loootai/looot-mcp) and [agent integrations](https://github.com/loootai/looot-agent-integrations) | Setup for coding agents and other MCP clients. |
| [Agent skills](https://github.com/loootai/looot-skills) and [workflow skills](https://github.com/loootai/gtm-skills) | Reusable workflows for research, enrichment, and prospecting. |
| [TypeScript](https://github.com/loootai/looot-js) and [Python](https://github.com/loootai/looot-python) | SDKs for searching and running data jobs. |
| [Automation workflows](https://github.com/loootai/looot-n8n-workflows) | Importable workflows for email lookup, company research, and rank checks. |

## Self-host and pay for what you use

<img src="self-hosting-cost.png" alt="Example monthly bill: $5 for Cloudflare Workers Paid and $10 of looot API usage, totaling $15 before overages or add-ons." width="100%">

For an app compatible with Cloudflare Workers, the Workers Paid plan starts at **$5 per month**. Add the looot calls you run from your prepaid wallet.

In the example above, $10 of data calls brings the monthly total to **$15**. Hosting above the included limits, databases, and other services can add costs. [Cloudflare Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/) · [looot catalog prices](https://looot.ai/public-catalog)

## Connect your agent

Start with **$2 free** when you sign in and choose a workspace, once per person. The [hosted catalog](https://looot.ai/public-catalog) covers 4,500+ data APIs. Agents can search for a tool, inspect pricing, and call it through MCP, the CLI, or HTTP.

```bash
claude mcp add --transport http looot https://api.looot.ai/mcp
```

[Setup instructions](https://looot.ai/skill.md) · [API docs](https://docs.looot.ai) · [looot.ai](https://looot.ai)

<a href="https://github.com/loootai/looot">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/loootai/looot/main/assets/looot-hero-dark.png">
    <img src="https://raw.githubusercontent.com/loootai/looot/main/assets/looot-hero-light.png" alt="How looot connects an agent to data providers through open connectors" width="100%">
  </picture>
</a>

## Project directory

<details>
<summary>See every original public project with a detected license</summary>

- [awesome-gtm](https://github.com/loootai/awesome-gtm)
- [awesome-looot-use-cases](https://github.com/loootai/awesome-looot-use-cases)
- [catalog-galaxy](https://github.com/loootai/catalog-galaxy)
- [gptr-looot-retriever](https://github.com/loootai/gptr-looot-retriever)
- [gtm-issue-radar](https://github.com/loootai/gtm-issue-radar)
- [gtm-skills](https://github.com/loootai/gtm-skills)
- [hermes-looot](https://github.com/loootai/hermes-looot)
- [homebrew-tap](https://github.com/loootai/homebrew-tap)
- [langchain-looot](https://github.com/loootai/langchain-looot)
- [llama-index-tools-looot](https://github.com/loootai/llama-index-tools-looot)
- [looot](https://github.com/loootai/looot)
- [action](https://github.com/loootai/looot-action)
- [activepieces](https://github.com/loootai/looot-activepieces)
- [ads](https://github.com/loootai/looot-ads)
- [agent-integrations](https://github.com/loootai/looot-agent-integrations)
- [ai-sdk](https://github.com/loootai/looot-ai-sdk)
- [attio](https://github.com/loootai/looot-attio)
- [battlecards](https://github.com/loootai/looot-battlecards)
- [chrome](https://github.com/loootai/looot-chrome)
- [clay-templates](https://github.com/loootai/looot-clay-templates)
- [cookbook](https://github.com/loootai/looot-cookbook)
- [crm](https://github.com/loootai/looot-crm)
- [csv-enrich](https://github.com/loootai/looot-csv-enrich)
- [dart](https://github.com/loootai/looot-dart)
- [dify](https://github.com/loootai/looot-dify)
- [docker](https://github.com/loootai/looot-docker)
- [dotnet](https://github.com/loootai/looot-dotnet)
- [elixir](https://github.com/loootai/looot-elixir)
- [go](https://github.com/loootai/looot-go)
- [hubspot](https://github.com/loootai/looot-hubspot)
- [instantly](https://github.com/loootai/looot-instantly)
- [intent](https://github.com/loootai/looot-intent)
- [java](https://github.com/loootai/looot-java)
- [jetbrains](https://github.com/loootai/looot-jetbrains)
- [js](https://github.com/loootai/looot-js)
- [kotlin](https://github.com/loootai/looot-kotlin)
- [lead-gen-agent](https://github.com/loootai/looot-lead-gen-agent)
- [local-leads](https://github.com/loootai/looot-local-leads)
- [lookalike](https://github.com/loootai/looot-lookalike)
- [make](https://github.com/loootai/looot-make)
- [mastra](https://github.com/loootai/looot-mastra)
- [mcp](https://github.com/loootai/looot-mcp)
- [mentions](https://github.com/loootai/looot-mentions)
- [monitor](https://github.com/loootai/looot-monitor)
- [n8n-workflows](https://github.com/loootai/looot-n8n-workflows)
- [network](https://github.com/loootai/looot-network)
- [php](https://github.com/loootai/looot-php)
- [plugin](https://github.com/loootai/looot-plugin)
- [python](https://github.com/loootai/looot-python)
- [reveal](https://github.com/loootai/looot-reveal)
- [reviews](https://github.com/loootai/looot-reviews)
- [ruby](https://github.com/loootai/looot-ruby)
- [rust](https://github.com/loootai/looot-rust)
- [score](https://github.com/loootai/looot-score)
- [seo](https://github.com/loootai/looot-seo)
- [seo-monitor](https://github.com/loootai/looot-seo-monitor)
- [sheets](https://github.com/loootai/looot-sheets)
- [signal-listener](https://github.com/loootai/looot-signal-listener)
- [signals](https://github.com/loootai/looot-signals)
- [skills](https://github.com/loootai/looot-skills)
- [swift](https://github.com/loootai/looot-swift)
- [tables](https://github.com/loootai/looot-tables)
- [techstack](https://github.com/loootai/looot-techstack)
- [vscode](https://github.com/loootai/looot-vscode)
- [warm-leads](https://github.com/loootai/looot-warm-leads)
- [watchlist](https://github.com/loootai/looot-watchlist)
- [zapier](https://github.com/loootai/looot-zapier)
- [zed](https://github.com/loootai/looot-zed)
- [n8n-nodes-looot](https://github.com/loootai/n8n-nodes-looot)
- [node-red-contrib-looot](https://github.com/loootai/node-red-contrib-looot)
- [reverse-engineer](https://github.com/loootai/reverse-engineer)
- [showcase](https://github.com/loootai/showcase)
- [twenty-app-looot](https://github.com/loootai/twenty-app-looot)
- [zeus](https://github.com/loootai/zeus)

</details>

[View all repositories](https://github.com/orgs/loootai/repositories)

**Open source for the win.**
