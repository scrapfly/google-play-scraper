<p align="center">
  <a href="https://scrapfly.io/scrapers/google-play"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Google Play Scraper for Python. App listings and reviews." width="100%">
  </picture></a>
</p>

# Google Play Scraper for Python

Start with a keyword search. Pass a list of package IDs to `scrape_apps` for app details or one ID to `scrape_reviews` for user feedback.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-google-play-app-reviews-and-data) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/google-play-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [google_play.py](google_play.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_apps` | `app_ids` | `lang`, `country` |
| `scrape_reviews` | `app_id` | `lang`, `country`, `sort`, `max_reviews`, `filter_score_with` |
| `scrape_search` | `query` | `lang`, `country` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_apps '{"app_ids": ["APP_IDS"]}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_apps`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "appId": {"type": "string"},
      "url": {"type": "string"},
      "title": {"type": "string"},
      "description": {"type": ["string", "null"]},
      "developer": {"type": ["string", "null"]},
      "genre": {"type": ["string", "null"]},
      "installs": {"type": ["string", "null"]},
      "score": {"type": ["number", "null"]},
      "ratings": {"type": ["integer", "null"]},
      "icon": {"type": ["string", "null"]},
      "free": {"type": ["boolean", "null"]},
      "price": {"type": ["number", "null"]},
      "developerAddress": {"type": ["string", "null"]},
      "comments": {"type": "array", "items": {"type": "string"}}
    }
  }
}
```

<details>
<summary><code>scrape_reviews</code> · reviewId, userName, content, score</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "reviewId": {"type": "string"},
      "userName": {"type": ["string", "null"]},
      "content": {"type": ["string", "null"]},
      "score": {"type": ["integer", "null"]},
      "at": {"type": ["integer", "null"]}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_search</code> · appId, title, developer, score</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "appId": {"type": "string"},
      "title": {"type": ["string", "null"]},
      "developer": {"type": ["string", "null"]},
      "score": {"type": ["number", "null"]},
      "icon": {"type": ["string", "null"]},
      "free": {"type": ["boolean", "null"]},
      "price": {"type": ["number", "null"]}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/google-play-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
