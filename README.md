# Reddit Scraper

Use [Reddit Scraper on Apify](https://apify.com/deepmine/reddit-scraper) to collect public Reddit posts, comments, user profiles, and subreddit data. Start from a keyword, Reddit URL, subreddit name, or username. The quickstarts on this page use the flagship Actor. For scheduled n8n workflows, agent prompts, and LangChain or LlamaIndex loaders, see [Preternix Reddit Workflows](https://github.com/DeepMine-Research/preternix-reddit-workflows).

<!-- price-sync: actor=deepmine/reddit-scraper -->
> **All-in price, checked December 21, 2026:** [Reddit Scraper](https://apify.com/deepmine/reddit-scraper) costs $0.07 on Free and $0.05 on Business per 1,000 results, for posts, comments, users and communities alike, with no start fee.
>
> For comparison, `trudax/reddit-scraper-lite` lists $1.80 on Free and $1.00 on Business per 1,000 results.
>
> **Running 100k+ rows a month?** Email [enterprise@preternix.com](mailto:enterprise@preternix.com) for a free 1,000-row side-by-side test and a Business plan cost projection.

## Copy-paste quickstart

Each snippet runs [Reddit Scraper](https://apify.com/deepmine/reddit-scraper) by its permanent Actor ID, `avf0RUdxmNzcfNrQL`, which stays the same even if the Actor is renamed. `maxTotalChargeUsd` stops the run at $0.05, well above what this small test costs at the price above.

Copy your `APIFY_TOKEN` from the [Apify integrations settings](https://console.apify.com/settings/integrations) first.

**Python** (`pip install "apify-client>=2.5"`)

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("avf0RUdxmNzcfNrQL").call(  # Reddit Scraper
    run_input={
        "searches": ["crm recommendation"],
        "searchType": "posts",
        "searchTime": "month",
        "maxResults": 10,
    },
    max_total_charge_usd=Decimal("0.05"),
)
if not isinstance(run, dict):  # apify-client 3 returns an object
    run = {"defaultDatasetId": run.default_dataset_id}
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

**Node.js or TypeScript** (`npm install apify-client`, save as `quickstart.mjs` or `quickstart.ts`)

```typescript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('avf0RUdxmNzcfNrQL').call( // Reddit Scraper
  {
    searches: ['crm recommendation'],
    searchType: 'posts',
    searchTime: 'month',
    maxResults: 10,
  },
  { maxTotalChargeUsd: 0.05 },
);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**cURL** (waits for the run, then prints the dataset as JSON)

```bash
curl -sS -X POST "https://api.apify.com/v2/acts/avf0RUdxmNzcfNrQL/run-sync-get-dataset-items?maxTotalChargeUsd=0.05" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"searches":["crm recommendation"],"searchType":"posts","searchTime":"month","maxResults":10}'
```

Ready inputs in [examples/presets](examples/presets), each checked against the Actor's input schema on December 15, 2026:

- [`quickstart.json`](examples/presets/quickstart.json): the input above, 10 posts from the last month for one search.
- [`subreddit-top-week.json`](examples/presets/subreddit-top-week.json): the top 25 posts of the week in one subreddit.
- [`brand-mentions-with-comments.json`](examples/presets/brand-mentions-with-comments.json): 20 new posts that mention a brand, with 10 comments each.

The same ID is on the Actor's **API** tab in Apify Console. The name `deepmine/reddit-scraper` works too (`deepmine~reddit-scraper` in REST URLs).

## Choose a Reddit Actor

Use the flagship for mixed inputs. Pick a specialist for a focused source or task.

| Actor | Use it for | Free | Starter | Business |
| --- | --- | ---: | ---: | ---: |
| [Reddit Scraper](https://apify.com/deepmine/reddit-scraper) | Search and collect posts, comments, users, and communities | $0.07 | $0.07 | $0.05 |
| [Reddit Posts Scraper](https://apify.com/deepmine/reddit-posts-scraper) | Read posts by keyword, subreddit, user, or URL | $0.07 | $0.07 | $0.05 |
| [Reddit Comments Scraper](https://apify.com/deepmine/reddit-comments-scraper) | Read comments and nested replies from thread URLs | $0.15 | $0.15 | $0.12 |
| [Subreddit Scraper](https://apify.com/deepmine/subreddit-scraper) | Collect posts from communities you already know | $0.07 | $0.07 | $0.05 |
| [Reddit Search Scraper](https://apify.com/deepmine/reddit-search-scraper) | Search by keyword across posts, comments, communities, or users | $0.07 | $0.07 | $0.05 |
| [Reddit API](https://apify.com/deepmine/reddit-api) | Get structured Reddit rows from URLs and search terms | $0.09 | $0.09 | $0.07 |
| [Reddit Subreddit Finder](https://apify.com/deepmine/reddit-subreddit-finder) | Discover communities by topic, with optional rules and activity | $0.69 | $0.69 | $0.35 |
| [Reddit Trends Finder](https://apify.com/deepmine/subreddit-trend-finder) | Rank rising, hot, or new threads by momentum | $0.99 | $0.99 | $0.55 |
| [Reddit Mentions Scraper](https://apify.com/deepmine/reddit-mentions-scraper) | Track brand mentions in posts and comments, with sentiment labels and change tracking | $0.45 | $0.45 | $0.22 |
| [Reddit Lead Generation Scraper](https://apify.com/deepmine/reddit-lead-gen-scraper) | Find public buying and recommendation requests | $0.45 | $0.45 | $0.22 |

Prices are USD per 1,000 delivered results, checked December 21, 2026 (UTC). Each Actor charges per result with no start fee. See the Store listings for all plans and current rates. For example, 10,000 flagship results cost $0.70 on Starter and $0.50 on Business.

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
