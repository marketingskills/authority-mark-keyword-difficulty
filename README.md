# Authority Mark Keyword Difficulty

Compare your domain with sites already ranking for a keyword. Check the top ten organic results against your Ahrefs Domain Rating. See where a lower-rated domain ranks and what the comparison leaves uncertain.

[Marketing Skills](https://marketingskills.net/skills/authority-mark-keyword-difficulty/) · [Install](#install) · [Try it](#try-it) · [Related skills](#related-skills) · [Licence](LICENSE)

## Install

Also included in [SEO Operator](https://github.com/marketingskills/seo). Skip the separate install if you already have the full pack.

```bash
npx skills add marketingskills/authority-mark-keyword-difficulty
```

## Try it

> Use $authority-mark-keyword-difficulty to assess “mobile bike repair” in the UK for my domain. List the top ten results, show any missing ratings and explain what the comparison tells us.

The standalone helper sends unauthenticated requests. For lookups with an Ahrefs API key, use the [SEO Operator version and setup instructions](https://github.com/marketingskills/seo/tree/main/skills/authority-mark-keyword-difficulty) or supply your own ratings.

## Read the comparison

Give the agent a keyword, your domain and the search market. It checks organic results and compares their Ahrefs Domain Ratings with yours. The first lower rating in the top ten is the Authority Mark.

For example, if your domain scores 45 and the first lower rating appears at position seven, inspect that page. Does it answer a different question? Could you offer better evidence? A lower rating alone cannot predict your rank.

The [method](SKILL.md) needs live results and domain ratings. Report missing data explicitly. For your own queries and clicks, use [Live Search Console Data](https://github.com/marketingskills/live-search-console-data).

## Related skills

- [SEO Operator](https://github.com/marketingskills/seo) · Choose from 30 skills for search visibility, technical audits and content.
- [SEO Growth Loop](https://github.com/marketingskills/seo-growth-loop) · Choose one search improvement and measure the result.
- [Live Search Console Data](https://github.com/marketingskills/live-search-console-data) · Find which pages gained or lost search traffic.

## License

[MIT](LICENSE)
