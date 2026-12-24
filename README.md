# Awesome Agent Web Access

A curated list of web search APIs, scrapers, crawlers, MCP servers, benchmarks, and standards for giving AI agents live web access.

Maintained by Brainfish, makers of Webcrawl (MIT). Every entry is sourced from official docs or repositories, prices are left out because they change often, and pull requests from any vendor or maintainer are welcome.

## Contents

- [Web Search APIs for AI Agents](#web-search-apis-for-ai-agents)
- [Crawling, Scraping and Markdown Extraction](#crawling-scraping-and-markdown-extraction)
- [MCP Servers for Web Access](#mcp-servers-for-web-access)
- [Agent Readiness and Web Standards](#agent-readiness-and-web-standards)
- [Side by Side Comparison Matrix](#side-by-side-comparison-matrix)
- [Independent Benchmarks and Datasets](#independent-benchmarks-and-datasets)
- [Related Awesome Lists and Directories](#related-awesome-lists-and-directories)
- [Contributing and License](#contributing-and-license)

## Web Search APIs for AI Agents

- [Brave Search API](https://brave.com/search/api/): Search from Brave's own index of web pages. The [LLM Context](https://api-dashboard.search.brave.com/documentation/services/llm-context) endpoint returns pre-extracted content for AI agents, LLM grounding, and RAG pipelines.
- [Exa](https://exa.ai/docs): Web search API designed for agents. The [Contents API](https://exa.ai/docs/contents/quickstart) extracts text, highlights, and summaries from a URL.
- [Linkup](https://docs.linkup.so/pages/documentation/get-started/introduction): Web search API for AI. Its [Fetch endpoint](https://docs.linkup.so/pages/documentation/endpoints/fetch/overview.md) returns LLM-ready markdown from a public URL.
- [Parallel](https://docs.parallel.ai/getting-started/overview): Web APIs for agents, including Search and Extract. The [Extract API](https://docs.parallel.ai/extract/extract-quickstart) converts a public URL into LLM-optimized markdown.
- [Perplexity Search API](https://docs.perplexity.ai/docs/search/quickstart): Returns ranked web results as JSON with title, URL, extracted page text, and dates. The [Context API](https://docs.perplexity.ai/docs/context/quickstart) fetches Markdown, HTML, links, and metadata from known URLs.
- [SerpApi](https://serpapi.com/): Real-time API for Google search results and other search engines, returning parsed structured data.
- [Tavily](https://docs.tavily.com/): Web search, page extraction, site crawling and mapping, and cited research, returned as LLM-ready content. Search can return result content [in markdown](https://docs.tavily.com/documentation/api-reference/endpoint/search).
- [TinySearch (TinyFish)](https://docs.tinyfish.ai/tinysearch/tutorial): Returns ranked search results as structured JSON with a title, snippet, and URL for each result. [TinyFetch](https://docs.tinyfish.ai/tinyfetch/index.md) returns page content as Markdown, HTML, or JSON.
- [Webcrawl](https://webcrawl.app/docs/api): Open-source (MIT) API for live web search, scrape, crawl, map, and extract. Scrape returns a URL as clean markdown or JSON. [OpenAPI spec](https://webcrawl.app/openapi.yml).
- [You.com](https://you.com/docs/welcome): Web Search API that returns ranked results plus page text, with highlights or full page content as Markdown or HTML.

## Crawling, Scraping and Markdown Extraction

- [Apify](https://docs.apify.com/): Platform built around Actors, packaged programs for scraping, automation, and data extraction, with an [MCP server](https://docs.apify.com/mcp).
- [Browserbase](https://docs.browserbase.com/welcome/introduction): Browser platform for agents, offering browsers, Fetch, and Search through one API.
- [Crawl4AI](https://github.com/unclecode/crawl4ai): Open-source (Apache-2.0) web crawler that turns web pages into clean Markdown and structured data. Can be run yourself with Python or Docker.
- [Diffbot Extract](https://www.diffbot.com/products/extract/): Uses computer vision and natural language processing to categorize a page and extract it into structured JSON.
- [Firecrawl](https://docs.firecrawl.dev/introduction): API that takes a URL, crawls it, and converts it into clean markdown or structured data. Source for local and self-hosted use is [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) (AGPL-3.0).
- [Jina Reader](https://jina.ai/reader/): Converts a URL into LLM-friendly text by prepending `r.jina.ai/`. Source: [jina-ai/reader](https://github.com/jina-ai/reader) (Apache-2.0).
- [ScraperAPI](https://www.scraperapi.com/): Web scraping API that handles proxies, browsers, and CAPTCHAs, with an [MCP server](https://docs.scraperapi.com/integrations/llm-integrations/mcp-server).
- [ScrapingBee](https://www.scrapingbee.com/): Web scraping API with proxy rotation and headless browsers, plus a [Markdown Scraper](https://www.scrapingbee.com/features/markdown-scraper/) that returns a page as clean Markdown.
- [Scrapling](https://github.com/D4Vinci/Scrapling): Python web scraping framework (BSD-3-Clause) with HTTP requests, stealth browsers, parsing, concurrent crawling, Markdown output, and an [MCP server](https://scrapling.readthedocs.io/en/latest/ai/mcp-server.html).
- [Spider](https://spider.cloud/): Web data API that returns a site as markdown or JSON, with [`/scrape`](https://spider.cloud/docs/) for one page and `/crawl` to follow links. Engine: [spider-rs/spider](https://github.com/spider-rs/spider) (MIT).
- [Webcrawl](https://webcrawl.app/docs/api): Scrape, crawl, and map endpoints that return clean markdown, with [self-hosting docs](https://webcrawl.app/docs/self-hosting) for the MIT engine.

## MCP Servers for Web Access

- [Apify MCP](https://github.com/apify/apify-mcp-server): Hosted at `https://mcp.apify.com`, or local stdio through the `@apify/actors-mcp-server` npm package (MIT). Runs Actors from Apify Store.
- [Brave Search MCP](https://github.com/brave/brave-search-mcp-server): Local server (MIT) with STDIO by default and optional HTTP transport. npm: `@brave/brave-search-mcp-server`.
- [Browserbase MCP](https://docs.browserbase.com/integrations/mcp/introduction): Hosted Streamable HTTP endpoint at `https://mcp.browserbase.com/mcp` that gives MCP clients a browser through Stagehand.
- [Crawl4AI MCP](https://crawl4ai.com/llms.txt): Hosted at `https://api.crawl4ai.com/mcp` (streamable HTTP).
- [Exa MCP](https://github.com/exa-labs/exa-mcp-server): Hosted at `https://mcp.exa.ai/mcp`. npm: `exa-mcp-server` (MIT).
- [Firecrawl MCP](https://github.com/firecrawl/firecrawl-mcp-server): Hosted at `https://mcp.firecrawl.dev/v2/mcp`, with cloud and self-hosted support. npm: `firecrawl-mcp` (MIT).
- [Jina MCP](https://github.com/jina-ai/MCP): Official Jina AI remote MCP server.
- [Linkup MCP](https://docs.linkup.so/pages/integrations/mcp/mcp): Hosted at `https://mcp.linkup.so/mcp`.
- [Parallel Search MCP](https://github.com/parallel-web/search-mcp): Hosted at `https://mcp.parallel.ai/mcp` for web search and page fetching (MIT). Setup: [Parallel MCP docs](https://docs.parallel.ai/integrations/mcp/quickstart).
- [Perplexity MCP](https://docs.perplexity.ai/docs/getting-started/integrations/mcp-server): Hosted at `https://api.perplexity.ai/mcp`, with sign-in through a Perplexity account or an API key.
- [ScraperAPI MCP](https://docs.scraperapi.com/integrations/llm-integrations/mcp-server): MCP server for scraping sites from an AI agent.
- [ScrapingBee MCP](https://mcp.scrapingbee.com/): Connects AI models to ScrapingBee for browsing, search, and extraction.
- [Scrapling MCP](https://scrapling.readthedocs.io/en/latest/ai/mcp-server.html): MCP server bundled with the Scrapling Python library.
- [SerpApi MCP](https://github.com/serpapi/serpapi-mcp): Hosted at `https://mcp.serpapi.com/mcp` (MIT) for Google and other search engine results.
- [Spider MCP](https://spider.cloud/mcp/): Hosted MCP server exposing the Spider API as tools.
- [Tavily MCP](https://github.com/tavily-ai/tavily-mcp): Remote server at `https://mcp.tavily.com/mcp/` and a local package. npm: `tavily-mcp` (MIT). Docs: [Tavily MCP](https://docs.tavily.com/documentation/mcp).
- [TinyFish MCP](https://docs.tinyfish.ai/mcp-integration): Hosted at `https://agent.tinyfish.ai/mcp`.
- [Webcrawl MCP](https://webcrawl.app/docs/mcp): Hosted at `https://webcrawl.app/mcp` with email sign-in, or local stdio through [`@webcrawl/mcp`](https://www.npmjs.com/package/@webcrawl/mcp) (MIT). Local mode runs without an API key. Source: [brainfish-ai/webcrawl](https://github.com/brainfish-ai/webcrawl).
- [You.com MCP](https://github.com/youdotcom-oss/mcp): Hosted at `https://api.you.com/mcp` (MIT), with a keyless endpoint at `https://api.you.com/mcp/free`.

Directories of MCP servers:

- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers): Community list of MCP servers.
- [Glama MCP directory](https://glama.ai/mcp/servers): Directory of MCP servers.

## Agent Readiness and Web Standards

- [llms.txt](https://llmstxt.org/): Proposal for an `/llms.txt` file that gives agents a concise guide to a website, often linking to markdown versions of pages.
- [Model Context Protocol](https://modelcontextprotocol.io/): Open protocol for connecting AI applications to tools and data sources.
- [MCP Registry](https://registry.modelcontextprotocol.io/): Registry of MCP servers. [About the registry](https://modelcontextprotocol.io/registry/about).
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html): Standard for describing HTTP APIs so clients and agents can discover endpoints and parameters.
- [Markdown versions of docs pages](https://llmstxt.org/): llms.txt recommends linking to markdown versions of pages. Many docs sites serve them by appending `.md` to a page URL, for example [llmstxt.org/index.md](https://llmstxt.org/index.md).
- [HTTP content negotiation](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Content_negotiation): How a client and server agree on a response format, including through the [Accept](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Accept) header.
- [Robots Exclusion Protocol (RFC 9309)](https://www.rfc-editor.org/rfc/rfc9309.html): Standard for `robots.txt`, which tells crawlers which parts of a site they may access. See also [Google's robots.txt introduction](https://developers.google.com/search/docs/crawling-indexing/robots/intro).
- [Sitemaps protocol](https://www.sitemaps.org/protocol.html): Format for `sitemap.xml` files that list a site's URLs.
- [IndexNow](https://www.indexnow.org/): Protocol for notifying participating search engines when URLs are added, updated, or deleted.

## Side by Side Comparison Matrix

Each cell is based on the linked official docs or repository. "Not stated" means the sources reviewed for this list do not say.

| Tool | License / Source | Primary Focus | Page Text / Markdown | MCP Server | Self-Hostable |
| --- | --- | --- | --- | --- | --- |
| [Apify](https://docs.apify.com/) | Hosted platform | Actors for scraping and automation | Depends on the Actor | [Yes](https://github.com/apify/apify-mcp-server) | Not stated |
| [Brave Search API](https://brave.com/search/api/) | Hosted API | Web search on Brave's index | [LLM Context](https://api-dashboard.search.brave.com/documentation/services/llm-context) returns pre-extracted content | [Yes, local](https://github.com/brave/brave-search-mcp-server) | Not stated |
| [Browserbase](https://docs.browserbase.com/welcome/introduction) | Hosted platform | Cloud browsers for agents | Fetch is listed as a product | [Yes](https://docs.browserbase.com/integrations/mcp/introduction) | Not stated |
| [Crawl4AI](https://github.com/unclecode/crawl4ai) | Apache-2.0 | Open-source crawler | Clean Markdown | [Yes, hosted](https://crawl4ai.com/llms.txt) | Yes |
| [Diffbot](https://www.diffbot.com/products/extract/) | Hosted API | Structured extraction | Structured JSON | Not stated | [Self-host option described for Diffbot Web Search](https://www.diffbot.com/) |
| [Exa](https://exa.ai/docs) | Hosted API | Web search for agents | [Contents API](https://exa.ai/docs/contents/quickstart) returns text, highlights, summaries | [Yes](https://github.com/exa-labs/exa-mcp-server) | Not stated |
| [Firecrawl](https://docs.firecrawl.dev/introduction) | AGPL-3.0 source | Scrape, crawl, search | Clean markdown | [Yes](https://github.com/firecrawl/firecrawl-mcp-server) | [Yes](https://github.com/firecrawl/firecrawl) |
| [Jina Reader](https://jina.ai/reader/) | Apache-2.0 source | URL to LLM-friendly text | LLM-friendly text, markdown formats | [Yes](https://github.com/jina-ai/MCP) | [Yes, open-source branch](https://github.com/jina-ai/reader) |
| [Linkup](https://docs.linkup.so/pages/documentation/get-started/introduction) | Hosted API | Web search for AI | [Fetch](https://docs.linkup.so/pages/documentation/endpoints/fetch/overview.md) returns markdown | [Yes](https://docs.linkup.so/pages/integrations/mcp/mcp) | Not stated |
| [Parallel](https://docs.parallel.ai/getting-started/overview) | Hosted API | Search and Extract | [Extract](https://docs.parallel.ai/extract/extract-quickstart) returns markdown | [Yes](https://github.com/parallel-web/search-mcp) | Not stated |
| [Perplexity](https://docs.perplexity.ai/docs/search/quickstart) | Hosted API | Search API and Agent API | Extracted page text; [Context API](https://docs.perplexity.ai/docs/context/quickstart) returns Markdown | [Yes](https://docs.perplexity.ai/docs/getting-started/integrations/mcp-server) | Not stated |
| [ScraperAPI](https://www.scraperapi.com/) | Hosted API | Web scraping | Not stated | [Yes](https://docs.scraperapi.com/integrations/llm-integrations/mcp-server) | Not stated |
| [ScrapingBee](https://www.scrapingbee.com/) | Hosted API | Web scraping | [Markdown Scraper](https://www.scrapingbee.com/features/markdown-scraper/) | [Yes](https://mcp.scrapingbee.com/) | Not stated |
| [Scrapling](https://github.com/D4Vinci/Scrapling) | BSD-3-Clause | Python scraping framework | Clean Markdown output | [Yes](https://scrapling.readthedocs.io/en/latest/ai/mcp-server.html) | Yes, local library |
| [SerpApi](https://serpapi.com/) | Hosted API | Search engine results | Parsed structured data | [Yes](https://github.com/serpapi/serpapi-mcp) | Not stated |
| [Spider](https://spider.cloud/) | MIT engine | Scraping and crawling API | Markdown or JSON | [Yes](https://spider.cloud/mcp/) | [Engine is MIT](https://github.com/spider-rs/spider) |
| [Tavily](https://docs.tavily.com/) | Hosted API | Search, extract, crawl, map | [Search can return markdown](https://docs.tavily.com/documentation/api-reference/endpoint/search) | [Yes](https://github.com/tavily-ai/tavily-mcp) | Not stated |
| [TinyFish](https://docs.tinyfish.ai/) | Hosted API | TinySearch and TinyFetch | [TinyFetch](https://docs.tinyfish.ai/tinyfetch/index.md) returns Markdown | [Yes](https://docs.tinyfish.ai/mcp-integration) | Not stated |
| [Webcrawl](https://webcrawl.app/docs/api) | MIT | Search, scrape, crawl, map, extract | Clean markdown | [Yes](https://webcrawl.app/docs/mcp) | [Yes](https://webcrawl.app/docs/self-hosting) |
| [You.com](https://you.com/docs/welcome) | Hosted API | Web search and extract | Full page as Markdown or HTML | [Yes](https://github.com/youdotcom-oss/mcp) | Not stated |

## Independent Benchmarks and Datasets

- [scraping-bench](https://github.com/opencoredev/scraping-bench) and [scrapingbench.com](https://www.scrapingbench.com/): Grades web data APIs on whether an agent completed scrape, search, map, and crawl tasks, checked by script.
- [search-api-hillclimb](https://github.com/Chinteyley/search-api-hillclimb): Hill-climb comparison of web search APIs on coding questions, with grounded scoring.
- [tavily-alternatives](https://github.com/KeithZhai/tavily-alternatives): Comparison of Tavily alternatives from vendor docs. The author works at TinyFish.
- [search-freshness-check](https://huggingface.co/datasets/keithzhai/search-freshness-check): Small, reproducible check of whether search APIs return fresh answers. The dataset card describes it as a spot check written by people at TinyFish.
- [Webcrawl vs Firecrawl scrape and map benchmark](https://webcrawl.app/benchmarks/scrape-and-map-vs-firecrawl): Vendor-published by Brainfish, makers of Webcrawl. Raw artifacts: [summary.json](https://webcrawl.app/benchmarks/scrape-map-firecrawl-2026-12-20/summary.json), [raw-results.json](https://webcrawl.app/benchmarks/scrape-map-firecrawl-2026-12-20/raw-results.json).

## Related Awesome Lists and Directories

- [BruceDone/awesome-crawler](https://github.com/BruceDone/awesome-crawler): Web crawlers and spiders in different languages.
- [felladrin/awesome-ai-web-search](https://github.com/felladrin/awesome-ai-web-search): Software for searching the web with the assistance of AI.
- [h4ckf0r0day/awesome-ai-web-scraping](https://github.com/h4ckf0r0day/awesome-ai-web-scraping): AI-powered web scraping tools, LLM-friendly crawlers, and MCP servers.
- [KeithZhai/web-search-apis-for-agents](https://github.com/KeithZhai/web-search-apis-for-agents): Search API providers compared in a sourced feature matrix.
- [lorien/awesome-web-scraping](https://github.com/lorien/awesome-web-scraping): Libraries, tools, and APIs for web scraping and data processing.
- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers): Collection of MCP servers.

## Contributing and License

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to add or correct an entry.

This list is released under [CC0 1.0 Universal](LICENSE).
