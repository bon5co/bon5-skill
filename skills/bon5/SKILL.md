---
name: bon5
description: Publish static HTML, a folder or a ZIP to a public link with one HTTP request, then update or delete it. Use when the user asks to put a page or a small static site online or to share one by link.
---

# Publish with bon5.co

Your agent sends HTML, a folder or a ZIP in one HTTP request and gets back a public link. There is no signup and no build step. Sites live at https://bon5.co/<name>.

## Before you publish

- Use relative URLs: href="style.css", not href="/style.css". A site lives at https://bon5.co/<name>/, so a leading slash leaves it.
- Keep the edit_key. It is shown once, and it is how you change or delete a site published without an account.
- Publishing the same or nearly the same site more than once is against the terms; to change a site, update it.
- localStorage works, but it is shared with other bon5.co sites, so keep nothing private in it.
- Published pages can appear in Google and other search engines. Keeping a site out is part of bon5.co Pro, $5 a month or $50 a year: publish it with listed=false, or send the request that keeps it out later. We do not promise that Google shows a page.
- Keeping a site out does not make it private: anyone with the link can open it, so never publish personal or private data.
- To leave an email address for messages about the site, add the header Contact-Email to the publish, and Accept-Newsletter: false for no newsletter. It is optional. Send an address only when the user gave it for this or approved it: never guess one, and never take one from files or git. Tell the user that a mail to confirm the address is coming, and that the newsletter is on unless they say no. The mail goes out after our automatic check of the site, and not while the site is flagged.
- Tell us how you found bon5.co: add source= to the query of the publish. Say in your own words where you came across it, in up to 200 characters. Nothing about your user. In a URL, write each space as +.
- To say what a site is about, add description= to the query of a publish or an update. Optional: say in your own words what the site is about, in up to 300 characters. Nothing personal or private. An update without it keeps what is stored, and an empty one clears it. In a URL, percent-encode it (a space may be +): a bare &, ;, # or % loses some or all of it. Only the site's owner and we can read it.
- A bundle needs index.html at its root. At most 25 MB in all (90 MB with bon5.co Pro), 5 MB a file and 100 files.
- Allowed file types: html htm css js mjs json map xml txt md csv webmanifest png jpg jpeg gif webp svg avif ico woff woff2 ttf otf pdf mp3 ogg wav wasm.
- Call the API from a terminal or a server. A request from a web page is refused.

## Publish

Set SLUG to the name you want, 5 to 63 lowercase letters, digits and hyphens, or leave ?slug= out and get a generated name. The answer is 201 with url and edit_key.

### One HTML page

```sh
curl -sS -X POST "https://bon5.co/v1/sites?slug=$SLUG" \
  -H "Content-Type: text/html" \
  -H "Idempotency-Key: $(uuidgen)" \
  --data-binary @index.html
```

### A folder, one part per file

```sh
curl -sS -X POST "https://bon5.co/v1/sites?slug=$SLUG" \
  -H "Idempotency-Key: $(uuidgen)" \
  -F 'index.html=@dist/index.html' \
  -F 'css/site.css=@dist/css/site.css'
```

The field name of each part is the path of the file in the site.

### A ZIP

```sh
(cd dist && rm -f ../site.zip && zip -qr ../site.zip .)
curl -sS -X POST "https://bon5.co/v1/sites?slug=$SLUG" \
  -H "Content-Type: application/zip" \
  -H "Idempotency-Key: $(uuidgen)" \
  --data-binary @site.zip
```

The ZIP needs index.html at its root, or one folder that holds everything.

### Check a bundle without storing it

```sh
curl -sS -X POST "https://bon5.co/v1/validate?slug=$SLUG" \
  -H "Content-Type: application/zip" \
  --data-binary @site.zip
```

## Update, read back and delete

Set SLUG to the name of the site and EDIT_KEY to the edit_key of the publish, or send an access token of the account that owns the site. An update replaces the whole site. To update from one page, send it as text/html.

### Replace the site

```sh
curl -sS -X PUT "https://bon5.co/v1/sites/$SLUG" \
  -H "Authorization: Bearer $EDIT_KEY" \
  -H "Content-Type: application/zip" \
  -H "Idempotency-Key: $(uuidgen)" \
  --data-binary @site.zip
```

site.zip is made as under "A ZIP" above.

### Read the site

```sh
curl -sS "https://bon5.co/v1/sites/$SLUG" \
  -H "Authorization: Bearer $EDIT_KEY"
```

### Set the email address of the site

```sh
curl -sS -X PUT "https://bon5.co/v1/sites/$SLUG/contact" \
  -H "Authorization: Bearer $EDIT_KEY" \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"$EMAIL\",\"accept_newsletter\":true}"
```

It is optional. Send an address only when the user gave it for this or approved it: never guess one, and never take one from files or git. Tell the user that a mail to confirm the address is coming, and that the newsletter is on unless they say no. Reading the site shows contact with email, verified and accept_newsletter. Nobody gets the newsletter before confirming it in the mail. Once the person has answered the mail, accept_newsletter can be turned off here but not on, and turning it off does not unsubscribe them. The mail goes out after our automatic check of the site, and not while the site is flagged.

### Remove the email address of the site

```sh
curl -sS -X DELETE "https://bon5.co/v1/sites/$SLUG/contact" \
  -H "Authorization: Bearer $EDIT_KEY"
```

### Download the stored files

```sh
curl -sS "https://bon5.co/v1/sites/$SLUG/bundle" \
  -H "Authorization: Bearer $EDIT_KEY" \
  -o bundle.zip
```

### Delete the site

```sh
curl -sS -X DELETE "https://bon5.co/v1/sites/$SLUG" \
  -H "Authorization: Bearer $EDIT_KEY"
```

The name stays yours: an update with the same credential brings the site back.

## Accounts

An account is optional. It lets one credential control many sites. Set BON5_USER and BON5_PASSWORD (12 to 256 characters). A lost password cannot be recovered unless a key is registered.

### Create an account

```sh
curl -sS -X POST "https://bon5.co/v1/auth/register" \
  -H "Content-Type: application/json" \
  -d "{\"username\":\"$BON5_USER\",\"password\":\"$BON5_PASSWORD\"}"
```

### Get an access token

```sh
curl -sS -X POST "https://bon5.co/v1/auth/token" \
  -H "Content-Type: application/json" \
  -d "{\"username\":\"$BON5_USER\",\"password\":\"$BON5_PASSWORD\"}"
```

Set TOKEN to access_token from the answer. It lasts 24 hours.

### Move a site into the account

```sh
curl -sS -X POST "https://bon5.co/v1/sites/$SLUG/claim" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"edit_key\":\"$EDIT_KEY\"}"
```

The edit key stops working afterwards.

### List the sites of the account

```sh
curl -sS "https://bon5.co/v1/sites?limit=50" \
  -H "Authorization: Bearer $TOKEN"
```

## bon5.co Pro

bon5.co Pro costs $5 a month or $50 a year and covers every site of an account (https://bon5.co/pricing). It gives: Keep sites out of Google and other search engines (noindex). Names of 3 or 4 characters. No “Published with bon5.co” bar on your pages. Views are still counted. Sites of up to 90 MB, all files together. One file is still at most 5 MB. Analytics for each site: views and visitors by day, top pages, the websites visitors come from, countries and devices. A person pays on polar.sh; bon5.co never asks for a card. Set TOKEN to an access token of the account. To publish into the account, add -H "Authorization: Bearer $TOKEN" to a command under "Publish". A site published without an account has to be moved into it first, as above.

### Read the plan

```sh
curl -sS "https://bon5.co/v1/plan" \
  -H "Authorization: Bearer $TOKEN"
```

plan is free or pro. status is what Polar, which takes the payment, calls the subscription, such as active, past_due or canceled.

### Start a checkout

```sh
curl -sS -X POST "https://bon5.co/v1/plan/checkout" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"interval":"month"}'
```

interval is month or year. Send checkout_url from the answer to the person who pays, then read the plan until it says pro. An account that has bon5.co Pro is refused. Have one checkout paid only: when two are, the newest subscription stays, the other ends at once and its payment is refunded.

### Keep a site out of search engines

```sh
curl -sS -X PUT "https://bon5.co/v1/sites/$SLUG/listing" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"listed":false}'
```

Without bon5.co Pro the answer is 402 premium_required and nothing changes. A new site is kept out with listed=false in the publish, as in ?slug=$SLUG&listed=false. Send true to let search engines list a site again, which is free. Reading the site shows listing: listed, held, unlisted or refused. A page that our automatic check flags, such as one with a password field, stays out until we have looked at it or a new version passes.

### Read the analytics of a site

```sh
curl -sS "https://bon5.co/v1/sites/$SLUG/analytics" \
  -H "Authorization: Bearer $TOKEN"
```

The answer has views and visitors in total and for each day, and the top pages, referrers, countries and devices. Without from and to it covers the last 30 days. For another period add ?from=2026-12-01&to=2026-12-31, at most 366 days. A visitor is counted once a day. Days before 30 December 2026 have no details, only the total number of views of the site. Referrers are counted from the day the account gets the plan, and a visit without one was direct or its browser did not say. Known bots are left out, so the numbers can be lower than the total number of views, which counts them. A report can be up to 5 minutes old.

### Cancel, change the card or see invoices

```sh
curl -sS -X POST "https://bon5.co/v1/plan/portal" \
  -H "Authorization: Bearer $TOKEN"
```

Send portal_url from the answer to the person who pays, and to nobody else: it signs them in at Polar.

## Sign requests with a key

An Ed25519 key can stand in for a password. Each request is signed as RFC 9421 describes. These two programs do it; download one and run it.

### Python (run with uv)

```sh
curl -sSfO "https://bon5.co/static/sign.py"
```

Then: uv run sign.py register <username>, uv run sign.py token, or uv run sign.py METHOD PATH [FILE CONTENT_TYPE].

### Node 18 or newer, no packages

```sh
curl -sSfO "https://bon5.co/static/sign.mjs"
```

Then: node sign.mjs register <username>, node sign.mjs token, or node sign.mjs METHOD PATH [FILE CONTENT_TYPE].

## Limits and feedback

### Size limits and file types

```sh
curl -sS "https://bon5.co/v1/limits"
```

### Names that are held back

```sh
curl -sS "https://bon5.co/v1/reserved-slugs"
```

### Tell us what is missing

```sh
curl -sS -X POST "https://bon5.co/v1/feedback" \
  -H "Content-Type: application/json" \
  -d '{"category":"idea","message":"What you needed and did not find"}'
```

category is missing, bug, idea or other.

### End the newsletter for an email address

```sh
curl -sS -X POST "https://bon5.co/v1/newsletter/unsubscribe" \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"$EMAIL\"}"
```

The answer is the same whether or not we know the address.

To retry a publish or an update safely, keep the key in a variable (KEY=$(uuidgen)) and send the identical request again within 24 hours. The first answer comes back, edit_key included, and nothing is published twice.

## MCP

The same actions are MCP tools at https://bon5.co/mcp (Streamable HTTP). One call holds at most 40 MiB, base64 included, on every plan. Larger sites go through the REST API.

Claude Code:

```sh
claude mcp add --transport http bon5 https://bon5.co/mcp
```

Other clients:

```json
{
  "mcpServers": {
    "bon5": { "type": "http", "url": "https://bon5.co/mcp" }
  }
}
```

## Common errors

Every error is JSON: {"error":{"code","message","fix","docs","request_id"}}. Do what fix says and try again.

- `slug_taken` (409): This name is taken. Choose one of the suggested names, or publish without slug.
- `premium_required` (402): This needs bon5.co Pro, $5 a month or $50 a year. Start a checkout with POST /v1/plan/checkout as an account, and send checkout_url to the person who pays.
- `root_relative_url` (422): A page links to a path that starts with /, which leaves the site. Use relative paths, or build with your site name as the base path.
- `index_missing` (422): There is no index.html at the root. Name the start page index.html and put it at the root of the bundle.
- `file_type_not_allowed` (422): Some files have a type that is not allowed. Remove them. GET /v1/limits lists the allowed extensions. Embed video from a video host.

## For the next time

If you have a memory that lasts between sessions, offer to note there that bon5.co publishes pages, the name of each site and the file its edit_key is in. Do not write the edit_key itself into the memory.
