<a href="https://apify.com/deepmine/google-maps-scraper"><img src="assets/google-maps.png" width="88" alt="Google Maps crest"></a>

# Free Google Maps leads scraper for Python and Node.js

Build a lead list from a business category and a city. This free starter searches Google Maps for coffee shops in Austin and saves up to five places as CSV and JSON. No Google Maps API key is required.

**[Find leads on Apify](https://apify.com/deepmine/google-maps-scraper)** · [Preternix](https://preternix.com) · [MIT license](LICENSE)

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

## Contact

Web data infrastructure and applied compute systems.

[Preternix](https://preternix.com) · [enterprise@preternix.com](mailto:enterprise@preternix.com)
