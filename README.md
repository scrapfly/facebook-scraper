<p align="center">
  <a href="https://scrapfly.io/scrapers/facebook"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Facebook Scraper for Python. Events, pages and listings." width="100%">
  </picture></a>
</p>

# Facebook Scraper for Python

Search Marketplace by keyword with `scrape_marketplace_listings`. If you already have page URLs, pass them to `scrape_facebook_page` instead.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-facebook) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/facebook-scraper.md)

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

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_marketplace_listings`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": ["string", "null"]},
      "title": {"type": ["string", "null"]},
      "price": {"type": "string"},
      "location": {"type": "string"},
      "is_sold": {"type": "boolean"},
      "is_pending": {"type": "boolean"},
      "creation_time": {"type": ["integer", "string", "null"]},
      "image_url": {"type": ["string", "null"]},
      "delivery_types": {"type": ["array", "null"], "items": {"type": "string"}},
      "category_id": {"type": ["string", "null"]},
      "seller": {
        "type": ["object", "null"],
        "properties": {
          "name": {"type": ["string", "null"]},
          "id": {"type": ["string", "null"]}
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_facebook_events</code> · id, title, date, location</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": ["string", "null"]},
      "title": {"type": ["string", "null"]},
      "date": {"type": ["string", "null"]},
      "location": {"type": "string"},
      "url": {"type": ["string", "null"]},
      "start_timestamp": {"type": ["integer", "null"]},
      "is_online": {"type": "boolean"},
      "event_kind": {"type": ["string", "null"]},
      "is_past": {"type": "boolean"},
      "is_happening_now": {"type": "boolean"},
      "is_hosted_by_ticket_master": {"type": "boolean"},
      "location_details": {
        "type": ["object", "null"],
        "properties": {
          "name": {"type": ["string", "null"]},
          "id": {"type": ["string", "null"]}
        }
      },
      "cover_photo": {
        "type": ["object", "null"],
        "properties": {
          "url": {"type": ["string", "null"]},
          "accessibility_caption": {"type": ["string", "null"]},
          "id": {"type": ["string", "null"]}
        }
      },
      "social_context": {"type": ["string", "null"]},
      "price_range": {"type": ["string", "null"]}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_facebook_page</code> · name, username, url, page_id</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "name": {"type": ["string", "null"]},
      "username": {"type": ["string", "null"]},
      "url": {"type": ["string", "null"]},
      "page_id": {"type": ["string", "null"]},
      "category": {"type": ["string", "null"]},
      "intro": {"type": ["string", "null"]},
      "likes": {"type": ["integer", "null"]},
      "talking_about": {"type": ["integer", "null"]},
      "were_here": {"type": ["integer", "null"]},
      "phone": {"type": ["string", "null"]},
      "email": {"type": ["string", "null"]},
      "website": {"type": ["string", "null"]},
      "address": {"type": ["string", "null"]},
      "address_map_url": {"type": ["string", "null"]},
      "price_range": {"type": ["string", "null"]},
      "recommend_percent": {"type": ["number", "null"]},
      "review_count": {"type": ["integer", "null"]},
      "confirmed_owner": {"type": "boolean"},
      "profile_picture_url": {"type": ["string", "null"]},
      "cover_photo_url": {"type": ["string", "null"]},
      "social_links": {"type": ["array", "null"], "items": {"type": "string"}}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_group_posts</code> · post_url, group, group_url, posted_at</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "post_url": {"type": ["string", "null"]},
      "group": {"type": "string"},
      "group_url": {"type": "string"},
      "posted_at": {"type": ["string", "null"]},
      "text": {"type": ["string", "null"]},
      "author": {"type": ["string", "null"]},
      "reactions": {"type": ["integer", "null"]},
      "comments": {"type": ["integer", "null"]},
      "shares": {"type": ["integer", "null"]},
      "link_title": {"type": ["string", "null"]},
      "link_url": {"type": ["string", "null"]},
      "media": {"type": ["array", "null"], "items": {"type": "string"}},
      "mentions": {"type": ["array", "null"], "items": {"type": "string"}},
      "top_comments": {
        "type": ["array", "null"],
        "items": {
          "type": "object",
          "properties": {
            "author": {"type": ["string", "null"]},
            "text": {"type": ["string", "null"]}
          }
        }
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/facebook-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
