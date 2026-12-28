# shortlinks

A URL shortener written in [Blood](https://blood-lang.org): a web page, a JSON API, and links and visit counts kept in SQLite.

> Blood is pre-alpha. This is an experiment, not a production service. It has no login: it listens on `127.0.0.1` only, and anyone who can reach it can create and delete links.

## Run it

```sh
blood run
```

Then open http://localhost:8080. The page loads [htmx](https://htmx.org) and its font from the internet, so it needs a connection.

| Variable | Default | |
|---|---|---|
| `PORT` | `8080` | Port to listen on |
| `LINKS_DB` | `shortlinks.db` | SQLite file, created if missing |
| `BASE_URL` | `http://localhost:$PORT` | Start of every `short_url` |

## Use the API

```sh
curl -X POST localhost:8080/api/links \
  -H 'content-type: application/json' \
  -d '{"url": "https://blood-lang.org", "code": "blood"}'

curl -i localhost:8080/blood
```

| Request | Answer |
|---|---|
| `POST /api/links` with `{"url", "code"?}` | `201` and the link. Without `code`, it gets a random one. `409` if the code is taken, `422` if the input is invalid, `415` if it isn't sent as `application/json` |
| `GET /api/links` | `200` and the newest 100 links |
| `GET /api/links/{code}` | `200` and the link with its visit count |
| `DELETE /api/links/{code}` | `204` |
| `GET /{code}` | `302` to the URL, and counts the visit |
| `HEAD /{code}` | `302` to the URL, without counting it |

Unknown codes answer `404`. Codes have 3 to 32 letters, digits, `-` or `_`. URLs must be `http` or `https`.

## Work on it

```
src/
  main.blood        Startup: opens the database, migrates and serves
  config.blood      Settings from the environment
  app.blood         Joins the routes of every part below
  problem.blood     How each failure is answered over HTTP
  links/            What the app does with links. Knows nothing about HTTP
    link.blood        A link and its errors
    links.blood       Create, get, list, visit and remove
    rules.blood       Valid URLs and codes
    store.blood       Schema and queries, private to this folder
  api/              The JSON API under /api/links
  redirects/        /{code}, the short links themselves
  web/              The page at / and the parts htmx asks for, under /web/
    web.blood         Its routes and what each one does
    page.blood        The whole page
    parts.blood       The form, the list and its rows
    messages.blood    What the page says when it refuses something
    style.blood       CSS
    script.blood      The JavaScript htmx doesn't cover
```

`api/`, `redirects/` and `web/` call `links/`, never the other way around, and only `links/` runs SQL.

```sh
blood test
blood check && blood lint
blood build -o ./shortlinks
```

Blood needs Clang 16 or newer. If yours is older, set `BLOOD_CC=/usr/bin/clang` on macOS.
