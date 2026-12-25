# Free Google Maps leads scraper for Python and Node.js

## Switch from Compass in 10 seconds

**From $0.05/1K places, all-in, $0 start, no login. 30x cheaper than the most used Google Maps scraper on Apify.** Change one Actor ID and keep your input:

```diff
- run = client.actor("compass/crawler-google-places").call(run_input=run_input)
+ run = client.actor("deepmine/google-maps-scraper").call(run_input=run_input)
```

<!-- price-sync: actor=deepmine/google-maps-scraper -->
| Price per 1,000 places | This Actor | `compass/crawler-google-places` | Cheaper |
| --- | ---: | ---: | ---: |
| Free | **$0.07** | $4.00 | 57x |
| Starter | **$0.07** | $3.00 | 42x |
| Scale | **$0.06** | $2.00 | 33x |
| Business | **$0.05** | $1.50 | 30x |
| Start fee | **$0** | $0.00005 per GB of memory | |

USD per 1,000 places, Apify Store list prices checked December 24, 2026. The headline is the smallest gap of the four plans, rounded down. Add-ons of the other Actor are left out. You need an Apify account and token to run it.

**Input mapping:** `searchStringsArray`, `locationQuery`, `maxCrawledPlacesPerSearch`, `startUrls`, `placeIds` and `maxReviews` keep their names. Website emails, phones, social links and every filter are in the price. Not offered: named employee leads and AI competitor analysis.

**Ready to import:** [n8n](https://github.com/Preternix/apify-n8n-templates/blob/main/drop-in/n8n/google-maps.json), [Make](https://github.com/Preternix/apify-n8n-templates/blob/main/drop-in/make/google-maps.json) and [MCP](https://github.com/Preternix/apify-n8n-templates/blob/main/drop-in/mcp/google-maps.json) files for this job, the [switch guide](https://preternix.com/switch/google-maps/) on [preternix.com](https://preternix.com), or [all templates](https://preternix.com/templates/).

Build a lead list from a business category and a city. This free starter searches Google Maps for coffee shops in Austin and saves up to five places as CSV and JSON. No Google Maps API key is required.

**[Find leads on Apify](https://apify.com/deepmine/google-maps-scraper)** · [Preternix](https://preternix.com) · [MIT license](LICENSE)

<a href="https://apify.com/deepmine/google-maps-scraper"><img src="assets/google-maps.png" width="88" alt="Google Maps crest"></a>

> **Running 100k+ rows a month?** Email [enterprise@preternix.com](mailto:enterprise@preternix.com) for a free 1,000-row side-by-side test and a Business plan cost projection.

### Switch from other Compass Actors in 10 seconds

Change the Actor ID to `deepmine/google-maps-scraper`. The last column says what happens to a saved input.

<!-- price-sync: ignore -->
| You use today | Starter | Business | Cheaper | Your input |
| --- | ---: | ---: | ---: | --- |
| `compass/google-maps-extractor` | $4.00 to **$0.07** | $2.10 to **$0.05** | **42x** | The same search, location and filter names |

USD per 1,000 results, Apify Store list prices checked December 24, 2026. "Cheaper" is the smallest gap over the Free, Starter, Scale and Business plans, rounded down. Start fees and add-ons of the other Actors are left out. Compare a small run with the columns your code reads before you move a schedule.

## Run your first search

Use Python 3.10+ or Node.js 22+. Both scripts use built-in libraries. You can try the example with available Apify Free plan credits. Check the Actor page for current pricing.

1. Copy [`.env.example`](.env.example) to `.env` in this folder.
2. Paste your [Apify token](https://console.apify.com/account/integrations) after `APIFY_TOKEN=`. Keep this file private.
3. Run **one** of the commands below from this folder.

### Python

```sh
python3 scrape.py --query "coffee shops" --location "Austin, TX, USA" --limit 5
```

### Node.js

```sh
node scrape.mjs --query "coffee shops" --location "Austin, TX, USA" --limit 5
```

For a dental directory, try `--query "dentist" --location "Boise, ID, USA"`. The limit applies to the whole search. A narrow query may return fewer places. Both scripts accept limits from 1 to 100.

## Read the results

Each successful run replaces `output/leads.csv` and `output/leads.json`. Start with `title`, `address`, `phone` and `website` for a contact list. Use `totalScore` and `reviewsCount` to prioritize businesses. Open `url` to verify the listing. Some places omit contact details.

For a quick spreadsheet filter, select rows with a phone number and an empty website. Check each listing before reaching out.

The JSON file preserves original values. CSV stores nested fields as JSON text and prefixes potential spreadsheet formulas with an apostrophe.

Both scripts call [deepmine/google-maps-scraper](https://apify.com/deepmine/google-maps-scraper) by permanent Actor ID `tCSAxbHnQ5BBxJOFK`.

If a request times out, check [Apify Console](https://console.apify.com/actors/runs) before starting another run.

## Call it with apify-client

The same Actor from your own Python code, on `apify-client` 2 or 3. `max_total_charge_usd` stops the run at $0.05.

**Python** (`pip install "apify-client>=2.5"`)

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("tCSAxbHnQ5BBxJOFK").call(  # Google Maps Scraper
    run_input={
        "searchStringsArray": ["coffee shops"],
        "locationQuery": "Austin, TX",
        "maxCrawledPlacesPerSearch": 10,
    },
    max_total_charge_usd=Decimal("0.05"),
)
if not isinstance(run, dict):  # apify-client 3 returns an object
    run = {"defaultDatasetId": run.default_dataset_id}
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it in n8n, Make, Claude or Cursor

The same input and the same $0.05 cap as above.

**n8n** (copy the block, click the canvas, press Ctrl+V)

```json
{
  "nodes": [
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.apify.com/v2/acts/tCSAxbHnQ5BBxJOFK/run-sync-get-dataset-items?maxTotalChargeUsd=0.05",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpBearerAuth",
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "{\"searchStringsArray\":[\"coffee shops\"],\"locationQuery\":\"Austin, TX\",\"maxCrawledPlacesPerSearch\":10}",
        "options": {
          "timeout": 310000
        }
      },
      "id": "57b65b78-d890-5f49-ab08-9c5c608d3f02",
      "name": "Google Maps Scraper",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        0,
        0
      ]
    }
  ],
  "connections": {}
}
```

Open the node and create a **Bearer Auth** credential with your Apify token. Every result row becomes one n8n item.

**Make** (add the **HTTP** app, module **Make a request**)

| Setting | Value |
| --- | --- |
| URL | `https://api.apify.com/v2/acts/tCSAxbHnQ5BBxJOFK/run-sync-get-dataset-items?maxTotalChargeUsd=0.05` |
| Method | `POST` |
| Header | Name `Authorization`, value `Bearer YOUR_APIFY_TOKEN` |
| Body type | `Raw`, content type `JSON (application/json)` |
| Request content | `{"searchStringsArray":["coffee shops"],"locationQuery":"Austin, TX","maxCrawledPlacesPerSearch":10}` |
| Parse response | `Yes` |
| Timeout | `300` |

Add an **Iterator** on `Data` to get one bundle per row. The n8n node and the Make module wait up to 5 minutes. For longer runs, start the run with `/runs` and read its dataset when it has finished.

**Claude, Cursor and other MCP clients** (sign in to Apify when asked)

```json
{
  "mcpServers": {
    "apify-google-maps-scraper": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=call-actor,deepmine/google-maps-scraper"
    }
  }
}
```

`call-actor` is the tool that accepts a spend cap, so ask your assistant to cap the run at $0.05.

## Contact

Web data infrastructure and applied compute systems.

[Preternix](https://preternix.com) · [enterprise@preternix.com](mailto:enterprise@preternix.com)
