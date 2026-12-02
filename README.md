# Reddit Scraper

Use [Reddit Scraper on Apify](https://apify.com/deepmine/reddit-scraper) to collect public Reddit posts, comments, user profiles, and subreddit data. Start from a keyword, Reddit URL, subreddit name, or username. The quickstarts on this page use the flagship Actor. For scheduled n8n workflows, agent prompts, and LangChain or LlamaIndex loaders, see [Preternix Reddit Workflows](https://github.com/DeepMine-Research/preternix-reddit-workflows).

## Choose a Reddit Actor

Use the flagship for mixed inputs. Pick a specialist for a focused source or task.

| Actor | Use it for | Free | Starter | Business |
| --- | --- | ---: | ---: | ---: |
| [Reddit Scraper](https://apify.com/deepmine/reddit-scraper) | Search and collect posts, comments, users, and communities | $0.49 | $0.39 | $0.29 |
| [Reddit Posts Scraper](https://apify.com/deepmine/reddit-posts-scraper) | Read posts by keyword, subreddit, user, or URL | $0.49 | $0.39 | $0.29 |
| [Reddit Comments Scraper](https://apify.com/deepmine/reddit-comments-scraper) | Read comments and nested replies from thread URLs | $0.49 | $0.39 | $0.29 |
| [Subreddit Scraper](https://apify.com/deepmine/subreddit-scraper) | Collect posts from communities you already know | $0.45 | $0.39 | $0.29 |
| [Reddit Search Scraper](https://apify.com/deepmine/reddit-search-scraper) | Search by keyword across posts, comments, communities, or users | $0.59 | $0.49 | $0.39 |
| [Reddit User Scraper](https://apify.com/deepmine/reddit-user-scraper) | Collect public profiles, posts, or comments from usernames | $0.49 | $0.39 | $0.29 |
| [Reddit API](https://apify.com/deepmine/reddit-api) | Get structured Reddit rows from URLs and search terms | $0.49 | $0.39 | $0.29 |
| [Reddit Subreddit Finder](https://apify.com/deepmine/reddit-subreddit-finder) | Discover communities by topic, with optional rules and activity | $0.99 | $0.79 | $0.59 |
| [Reddit Trends Finder](https://apify.com/deepmine/subreddit-trend-finder) | Rank rising, hot, or new threads by momentum | $1.49 | $1.19 | $0.79 |
| [Reddit Mentions Scraper](https://apify.com/deepmine/reddit-mentions-scraper) | Find posts and comments mentioning a brand or phrase | $0.59 | $0.49 | $0.39 |
| [Reddit Lead Generation Scraper](https://apify.com/deepmine/reddit-lead-gen-scraper) | Find public buying and recommendation requests | $0.59 | $0.49 | $0.39 |
| [Reddit Brand Monitor](https://apify.com/deepmine/reddit-brand-monitor) | Track brand mentions and engagement | $0.59 | $0.49 | $0.39 |
| [Reddit Sentiment Tracker](https://apify.com/deepmine/reddit-sentiment-tracker) | Find mentions with sentiment labels and scores | $0.59 | $0.49 | $0.39 |

Prices are USD per 1,000 delivered results, checked December 2, 2026 (UTC). Each Actor charges per result with no start fee. See the Store listings for all plans and current rates. For example, 10,000 flagship results cost $3.90 on Starter and $2.90 on Business.

## Run a keyword search

Set `APIFY_TOKEN` in your shell from [Apify integrations](https://console.apify.com/settings/integrations). You do not need a Reddit account or API key. Run one command from the repository root. Each command starts a separate billable run, capped at $0.10 in Actor event charges, and prints its dataset as a JSON array.

| Client | Requirement | Command |
| --- | --- | --- |
| [Python](examples/python/run.py) | Python 3.10+ | `python3 examples/python/run.py` |
| [Node.js](examples/node/run.mjs) | Node.js 20+ | `node examples/node/run.mjs` |
| [curl](examples/curl/run.sh) | Bash and curl 7.55+ | `bash examples/curl/run.sh` |

Append `--dry-run` to print the input without a token or API call, or pass the path to your own JSON file. For long jobs, use the [asynchronous runs API](https://docs.apify.com/api/v2/act-runs-post) and fetch the completed run's dataset.

This [default input](examples/input.json) searches for Shopify posts from the past month and returns up to ten rows:

```json
{
  "searches": ["Shopify"],
  "searchType": "posts",
  "searchSort": "relevance",
  "searchTime": "month",
  "maxItemsPerSource": 10,
  "maxResults": 10,
  "includeComments": false,
  "includeNSFW": false
}
```

For other sources, see the [flagship input form](https://apify.com/deepmine/reddit-scraper/input-schema). Set `includeComments` to `true` on a thread URL to collect its replies. Use `searchType: "comments"` to find comments by keyword. `maxItemsPerSource` caps collection from each source, while `maxResults` caps the total across row types.

## Use cited Markdown for RAG

Run `python3 examples/python/run.py examples/rag-input.json` to search for a small set of posts with `"outputFormat": "rag_markdown"`. Eligible post and comment rows keep their standard fields and add:

| Field | Use |
| --- | --- |
| `ragMarkdown` | Text to index or pass to a model. |
| `ragChunkId` | Stable identifier to deduplicate and update documents. |
| `ragMetadata.url` | Reddit permalink to cite in answers. |

Skip rows without cited Markdown. Keep each source URL with its chunk and treat Reddit text as source material. For ready-made adapters, use the [LangChain and LlamaIndex guide](https://github.com/DeepMine-Research/preternix-reddit-workflows#load-cited-markdown-for-rag).

## Connect an AI agent with MCP

- **Claude Desktop:** Merge the entry from [claude_desktop_config.json](mcp/claude_desktop_config.json) into your local config, replace `YOUR_APIFY_TOKEN`, and restart Claude Desktop. This needs Node.js 22 or later and `npx`.
- **Cursor:** Merge the entry from [cursor_mcp.json](mcp/cursor_mcp.json), connect the server, and sign in to Apify. The [official Apify MCP docs](https://docs.apify.com/mcp) cover other clients.

Try: "Find up to 10 recent Reddit posts about Shopify using `deepmine/reddit-scraper`. Check the Actor input with `fetch-actor-details`, then use `call-actor` with `callOptions.maxTotalChargeUsd` set to `0.10`. Request `rag_markdown` and cite a Reddit permalink for each finding."

## Import an n8n workflow

Import [workflow.json](n8n/workflow.json). In **Run Actor**, select a **Header Auth** credential named `Authorization` with value `Bearer YOUR_APIFY_TOKEN`, using your own token. **Manual Trigger** runs the same flagship search and reads its dataset. For scheduled brand alerts, lead research, and subreddit digests, see [the workflow kit](https://github.com/DeepMine-Research/preternix-reddit-workflows#import-an-n8n-workflow).

## Standard output

This excerpt from a historical Reddit Posts Scraper dataset shows fields also present in the flagship dataset. Values vary by result.

```json
{
  "dataType": "post",
  "id": "t3_1xzei0t",
  "title": "Is Shopify still worth it?",
  "url": "https://www.reddit.com/r/shopify/comments/1xzei0t/is_shopify_still_worth_it/",
  "communityName": "r/shopify",
  "upVotes": 0,
  "commentsCount": 58,
  "createdAt": "2026-11-18T12:53:46Z"
}
```

Use `dataType` to distinguish posts, comments, profiles, and communities. Use the Reddit item identifier to deduplicate rows. Apify datasets can also be exported as CSV or XLSX.

## Historical benchmark

These November 27, 2026 measurements cover a Shopify search and a browse of r/Entrepreneur. Both targeted ten post rows and excluded comments. Field fill is the share of selected fields that had a value.

| Actor | Mean time | Field fill | Complete cases |
| --- | ---: | ---: | ---: |
| `deepmine/reddit-posts-scraper` | 5.15 s | 100.0% | 2/2 |
| `automation-lab/reddit-scraper` | 12.53 s | 100.0% | 2/2 |
| `trudax/reddit-scraper-lite` | 42.11 s | 100.0% | 1/2 |

Run `python3 bench/reproduce.py --dry-run` to see the [historical inputs](bench/cases.json). Run `python3 bench/reproduce.py` to replay those two inputs on the current Reddit Posts Scraper and measure wall time and row count. Replay starts two billable runs. Times and results can change as sources update.

## Local checks

Install `pytest` and `jsonschema`, then run `python3 -m pytest -q` with Node.js and Bash on your path. The tests do not run any Actors. Set `COMPANION_CHECK_LIVE=1` to compare the examples, supported fields, and current pricing with public Apify metadata.

The companion code is available under the [MIT License](LICENSE).
