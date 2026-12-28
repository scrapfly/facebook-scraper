<p align="center">
  <a href="https://scrapfly.io/scrapers/facebook"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Facebook Scraper for Python. Events, pages and listings." width="100%">
  </picture></a>
</p>

# Facebook Scraper for Python

Search Marketplace by keyword with `scrape_marketplace_listings`. If you already have page URLs, pass them to `scrape_facebook_page` instead.

[Guide](https://scrapfly.io/blog/posts/how-to-scrape-facebook) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/facebook-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [facebook.py](facebook.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_facebook_events` | None | `event_name`, `attempts` |
| `scrape_facebook_page` | `page_urls` | None |
| `scrape_group_posts` | `group_urls` | None |
| `scrape_marketplace_listings` | None | `query` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_marketplace_listings '{"query": "QUERY"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/facebook-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
