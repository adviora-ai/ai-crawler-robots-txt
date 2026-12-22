# robots.txt rules for AI crawlers

Copy-paste `robots.txt` rules for GPTBot, OAI-SearchBot, ClaudeBot, Claude-SearchBot, PerplexityBot and other AI user agents.

Last checked against the official documentation: 22 December 2026.

## Pick a file

| Your goal | Use this file |
|---|---|
| Let AI search and AI training crawlers read your site | [allow-all-ai.txt](allow-all-ai.txt) |
| Appear in AI search, but opt out of model training | [allow-search-block-training.txt](allow-search-block-training.txt) |
| Ask all of these AI bots to stay out | [block-all-ai.txt](block-all-ai.txt) |

## How to use it

1. Open the file that matches your goal.
2. Copy the rules into the `robots.txt` file at the root of your domain, for example `https://example.com/robots.txt`.
3. Keep your existing rules for other bots.
4. Repeat this for each subdomain, because each one needs its own `robots.txt`.
5. Check your firewall or CDN. It can block a crawler even when `robots.txt` allows it.

## What each bot does

| User agent | Company | Purpose | Follows robots.txt? |
|---|---|---|---|
| `GPTBot` | OpenAI | Model training | Yes |
| `OAI-SearchBot` | OpenAI | ChatGPT search results | Yes |
| `ChatGPT-User` | OpenAI | Opens a page when a user asks | May not apply |
| `ClaudeBot` | Anthropic | Model training | Yes |
| `Claude-SearchBot` | Anthropic | Claude search results | Yes |
| `Claude-User` | Anthropic | Opens a page when a user asks | Yes |
| `PerplexityBot` | Perplexity | Perplexity search results | Yes, according to Perplexity |
| `Perplexity-User` | Perplexity | Opens a page when a user asks | Generally no |

## Common mistakes

**Blocking GPTBot and expecting to leave ChatGPT search.** GPTBot and OAI-SearchBot are separate settings. Blocking one does not block the other.

**Forgetting private paths.** A bot that has its own group in `robots.txt` ignores the rules under `User-agent: *`. If you block `/admin/` for everyone, repeat that line in the AI group too.

**Treating robots.txt as security.** It is a request, not a lock. Protect private pages with a login or firewall rule.

**Expecting instant results.** OpenAI says a change can take about 24 hours to affect search. Allowing a crawler also does not guarantee that an AI engine will mention or cite you.

## Official documentation

- [OpenAI crawlers](https://developers.openai.com/api/docs/bots)
- [Anthropic crawlers](https://support.claude.com/en/articles/8896518)
- [Perplexity crawlers](https://docs.perplexity.ai/docs/resources/perplexity-crawlers)

## Next step

Once crawlers can read your site, check whether AI engines mention it:

- [Run a free AI visibility check](https://adviora.ai/audit-report/?utm_source=github&utm_medium=referral&utm_campaign=ai-crawler-robots-txt)
- [Read the guide: which AI crawlers to allow in robots.txt](https://adviora.ai/knowledge-hub/ai-crawler-access-audit-robots-txt/?utm_source=github&utm_medium=referral&utm_campaign=ai-crawler-robots-txt)

## Contributing

Found a new crawler or an outdated rule? Open an issue with a link to the official source.

Maintained by [Adviora](https://adviora.ai/?utm_source=github&utm_medium=referral&utm_campaign=ai-crawler-robots-txt), an AI search visibility and SEO platform. Not affiliated with OpenAI, Anthropic or Perplexity.

This repository is shared for general information only. Test any change before using it on a live site.
