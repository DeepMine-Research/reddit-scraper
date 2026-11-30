# Reddit Scraper

Search public Reddit posts or browse subreddits. Get post links, scores, comment counts, and timestamps through the hosted Actor. The Python, Node.js, curl, n8n, and MCP examples call [`deepmine/reddit-posts-scraper`](https://apify.com/deepmine/reddit-posts-scraper) on Apify.

**GitHub topics:** `reddit-scraper` `reddit-api` `subreddit-scraper` `social-listening` `mcp-server` `n8n-workflow` `apify-actor` `rag-data`

## How it works

Use the dataset for topic research or community monitoring. The quick start searches for Shopify discussions from the past month, caps the run at ten rows, and excludes comments and NSFW posts.

The three command line examples run the Actor and print its default dataset as a JSON array. Apify stores the results under your account, so you can inspect the dataset later or pass the JSON to another program.

## Quick start

Set `APIFY_TOKEN` in your shell using a token from [Apify integrations](https://console.apify.com/settings/integrations). Run one command from the repository root. Each command starts a separate run.

| Client | Requirement | Command |
| --- | --- | --- |
| [Python](examples/python/run.py) | Python 3.10+ | `python3 examples/python/run.py` |
| [Node.js](examples/node/run.mjs) | Node.js 20+ | `node examples/node/run.mjs` |
| [curl](examples/curl/run.sh) | Bash and curl 7.55+ | `bash examples/curl/run.sh` |

Append `--dry-run` to print the input without a token or API call, or pass the path to your JSON input. For long jobs, use the [asynchronous runs API](https://docs.apify.com/api/v2/act-runs-post) and fetch the completed run's dataset. The synchronous endpoint waits up to 300 seconds.

## Actor input

The commands and n8n workflow use this [example input](examples/input.json):

```json
{
  "searches": [
    "Shopify"
  ],
  "searchSort": "relevance",
  "searchTime": "month",
  "maxItemsPerSource": 10,
  "maxResults": 10,
  "includeComments": false,
  "includeNSFW": false,
  "maximizeCoverage": false
}
```

Find more options in the [hosted input form](https://apify.com/deepmine/reddit-posts-scraper/input-schema). Set a small result limit while testing. Runs are billed under your Apify account.

## MCP for Claude Desktop and Cursor

These snippets launch the official [Apify MCP server](https://docs.apify.com/mcp) with `npx` and select this Actor as a tool. The MCP server requires Node.js 22 or later. Merge the `mcpServers` entry into the configuration for [Claude Desktop](mcp/claude_desktop_config.json) or [Cursor](mcp/cursor_mcp.json). Replace `YOUR_APIFY_TOKEN` in your local copy and restart the client.

Example prompt:

> Find up to 10 posts mentioning Shopify in the past month. Exclude comments and return titles, links, and comment counts.

## n8n workflow

Import [workflow.json](n8n/workflow.json) in n8n. In the **Run Actor** HTTP Request node, create or select a **Header Auth** credential with name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`, using your actual token. Run **Manual Trigger** to fetch the default dataset. Edit the JSON body to change the search.

## Output fields

This sample is a real dataset item from the November 27, 2026 benchmark, with only the fields below shown. Values vary by result.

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

| Field | Meaning |
| --- | --- |
| `dataType` | Record category, `post` here. |
| `id` | Reddit's full item identifier. |
| `title` | Post title. |
| `url` | Link to the thread. |
| `communityName` | Subreddit name. |
| `upVotes` | Score returned by Reddit. |
| `commentsCount` | Comment count for the post. |
| `createdAt` | Post creation time in UTC. |

See the [Actor page](https://apify.com/deepmine/reddit-posts-scraper) for more fields. Apify datasets can also be exported as CSV or XLSX.

## Pricing

USD per 1,000 results or events, checked against [Apify pricing](https://apify.com/deepmine/reddit-posts-scraper/pricing) on November 30, 2026 (UTC). The table uses the API's tier names. Your Apify account tier determines the rate.

| Event | FREE | BRONZE | SILVER | GOLD |
| --- | ---: | ---: | ---: | ---: |
| Base (results) | $0.49 | $0.49 | $0.42 | $0.34 |

The billing unit is a delivered result. Comments have the same rate as posts if enabled. See the Store page for current rates.

## Benchmark

Historical Apify cloud measurements, November 27, 2026. A Shopify keyword search and a browse of the Entrepreneur subreddit. Both excluded comments. The suite targeted 10 rows per case. Times are means for reported runs; field fill is the share of selected fields that had values. N/A means there was no measurement.

| Actor | Mean time | Field fill | Complete cases |
| --- | ---: | ---: | ---: |
| `deepmine/reddit-posts-scraper` | 5.15 s | 100.0% | 2/2 |
| `automation-lab/reddit-scraper` | 12.53 s | 100.0% | 2/2 |
| `trudax/reddit-scraper-lite` | 42.11 s | 100.0% | 1/2 |

Inspect the [historical inputs](bench/cases.json) with `python3 bench/reproduce.py --dry-run`. Run `python3 bench/reproduce.py` to replay both inputs on the current build and measure wall time and row count. Replay starts two billable runs. Times and results can change as sources update.

## FAQ

### Do I need to register a Reddit OAuth client?

No. These examples authenticate to Apify. The Actor reads public Reddit sources.

### How can I filter by timeframe and sort?

Keyword search uses `searchTime` and `searchSort`; subreddit browsing uses `time` and `sort`.

### What do the two row limits control?

`maxItemsPerSource` caps posts from each source. `maxResults` caps the combined output, including comments if enabled.

### Can I include replies?

Set `includeComments` to `true` to collect comments and replies. Each delivered comment is billed as its own result.

### How much do 10,000 results cost?

The result events cost $4.90 on BRONZE or $3.40 on GOLD. Comments share the same rate.

## Local checks

Install `pytest` and `jsonschema`, then run `python3 -m pytest -q` with Node.js and Bash on your path. The tests use captured schema constraints and do not run the Actor. Set `COMPANION_CHECK_LIVE=1` to also compare the examples and pricing snapshot with public Apify metadata.

The companion code is available under the [MIT License](LICENSE).
