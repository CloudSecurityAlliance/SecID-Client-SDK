# Build a SecID Client

This document contains everything an AI assistant needs to generate a working SecID client in any language. It is the primary artifact of this repository.

## What You're Building

An HTTP client for a single API endpoint that resolves security knowledge identifiers to URLs. The API is simple; the value is in correctly handling the response.

**Base URL:** `https://secid.cloudsecurityalliance.org`
**Endpoint:** `GET /api/v1/resolve?secid={encoded_secid}`
**Auth:** None. No API keys, no tokens, no headers.

## The One Encoding Gotcha

SecID strings use `#` to separate subpath identifiers:

```
secid:advisory/mitre.org/cve#CVE-2021-44228
```

In a URL query parameter, `#` is the fragment delimiter. You must encode it:

```
CORRECT: /api/v1/resolve?secid=secid:advisory/mitre.org/cve%23CVE-2021-44228
WRONG:   /api/v1/resolve?secid=secid:advisory/mitre.org/cve#CVE-2021-44228
```

**Implementation:** Use your language's query-parameter encoder on the whole SecID (`urllib.parse.quote(s, safe="")`, `encodeURIComponent`, `url.QueryEscape`). Do NOT hand-roll `replace("#", "%23")` — it leaves `&`, `?`, spaces, and other reserved characters unencoded, which corrupts the query. A correct encoder handles `#` (and everything else) for you.

The server decodes a space sent as either `%20` or `+`, so any of those encoders works. The reference clients go one step further and produce byte-identical output: everything except `A-Z a-z 0-9 - _ . ~` is percent-encoded as UTF-8, so a space is `%20`. Go replaces the `+` that `url.QueryEscape` emits for a space, and TypeScript also encodes the `!'()*` that `encodeURIComponent` leaves bare.

Encoding `#` is the historical #1 failure mode for new clients; full query-encoding closes it and the other reserved-character bugs at once.

## Request Format

```
GET /api/v1/resolve?secid={secid_with_hash_encoded}
Accept: application/json
```

The `secid` parameter value must be query-encoded as a whole (the encoder turns `#` into `%23`, `&` into `%26`, and so on). The server URL-decodes the parameter, so full encoding is safe.

**No request body.** It's a GET with a query parameter. The server returns JSON with `Content-Type: application/json`.

## Response Envelope

Every response — success or failure — has the same shape:

```json
{
  "secid_query": "secid:advisory/mitre.org/cve#CVE-2021-44228",
  "status": "found",
  "results": [...],
  "message": null
}
```

| Field | Type | Always Present | Description |
|-------|------|----------------|-------------|
| `secid_query` | string | Yes | Exactly what the client sent, echoed back (decoded form) |
| `status` | string | Yes | How the query was processed |
| `results` | array | Yes | Zero or more result objects (may be empty) |
| `message` | string | On `not_found`/`error` (and sometimes `found`/`corrected`/`related`) | Human/AI-readable guidance |

**Tolerate unknown fields:** The server adds optional fields ahead of the SDK — such as top-level `filter` (`{country, total_before_filter}`) and `error_id`, or per-result `lang`, edition fields (`version`, `is_latest`, ...) and format metadata (`content_type`, `parsability`, `schema`, `parsing_instructions`, `auth`). Never use strict schema deserialization (`DisallowUnknownFields`, `additionalProperties: false`, etc.) that rejects responses with unrecognized keys.

## Five Status Values

| Status | Meaning | What to Do |
|--------|---------|------------|
| `found` | Exact match | Use the results directly |
| `corrected` | Server fixed the input and resolved it | Show the corrected SecID; use the results |
| `related` | Partial match; here's what we have | Display registry data; guide user to refine query |
| `not_found` | Nothing matched | Show the `message` field; suggest alternatives |
| `error` | Structurally unparseable input | Show the `message` field; check input format |

**`found` vs `corrected`:** Compare `secid_query` with `results[].secid`. If they differ, the server corrected the input. For example, `secid:advisory/redhat.com/RHSA-2026:1234` gets corrected to `secid:advisory/redhat.com/errata#RHSA-2026:1234` — the user put the identifier as the name instead of the subpath.

**`related`:** The server recognized something (a valid type, a valid namespace) but couldn't fully resolve. Results contain registry data about what's available. This commonly happens when `version_required` sources are queried without a version.

## Two Result Types

Results come in two flavors. Distinguish them by checking for the `weight` field.

### Resolution Result (has `weight` + `url`)

The query resolved to a specific URL:

```json
{
  "secid": "secid:advisory/mitre.org/cve#CVE-2021-44228",
  "weight": 100,
  "url": "https://www.cve.org/CVERecord?id=CVE-2021-44228"
}
```

- **`secid`** — The fully-qualified SecID for this result
- **`weight`** — Match quality: 100 = authoritative primary source, 50 = secondary/indirect
- **`url`** — The resolved URL where this resource lives

### Registry Result (has `data`)

The query returned registry metadata (browsing/discovery):

```json
{
  "secid": "secid:advisory/mitre.org/cve",
  "data": {
    "official_name": "Common Vulnerabilities and Exposures",
    "common_name": "CVE",
    "urls": [
      {"type": "website", "url": "https://cve.org"}
    ],
    "patterns": ["^CVE-\\d{4}-\\d{4,}$"],
    "examples": ["CVE-2024-1234", "CVE-2021-44228"]
  }
}
```

- **`secid`** — The SecID this data describes
- **`data`** — Registry metadata (contents vary by query depth)

**How to distinguish:** If a result has `weight` and `url`, it's a resolution result. If it has `data`, it's a registry result. They never overlap.

## Working with Weights

Multiple results are normal. A single CVE query may return:

```json
{
  "results": [
    {"secid": "secid:advisory/mitre.org/cve#CVE-2021-44228", "weight": 100, "url": "https://www.cve.org/CVERecord?id=CVE-2021-44228"},
    {"secid": "secid:advisory/mitre.org/cve#CVE-2021-44228", "weight": 50, "url": "https://github.com/CVEProject/cvelistV5/blob/main/cves/2021/44xxx/CVE-2021-44228.json"},
    {"secid": "secid:advisory/mitre.org/cve#CVE-2021-44228", "weight": 50, "url": "https://cveawg.mitre.org/api/cve/CVE-2021-44228"}
  ]
}
```

Same resource, three access methods. Weight 100 is the primary human-readable page; weight 50 entries are machine-readable alternatives.

**Sort results by weight descending.** The highest-weight result is the best default. For a "just give me the URL" helper, return `results[0].url` after sorting.

**Weight scale:**
- **100** — Authoritative primary source (this is THE place to go)
- **80** — High-quality secondary source
- **50** — Alternative access method, indirect reference, or secondary mirror

## Cross-Source Search

Omit the namespace to search across all sources of that type:

```
secid:advisory/CVE-2021-44228
```

This returns every advisory source that knows about CVE-2021-44228 — MITRE, NVD, Red Hat, SUSE, etc. Results have different SecIDs showing where each match was found.

This is powerful for "show me everything about this vulnerability" use cases.

## Version Disambiguation

Some sources require a version (OWASP Top 10, NIST CSF). When you query without one:

```
secid:control/nist.gov/csf
```

The response has `status: "related"` with registry data listing available versions. The client should detect this and prompt the user to specify a version:

```
secid:control/nist.gov/csf@2.0
```

Detect version-required: when `status` is `related` and the `data` contains version information, suggest adding `@version` to the query.

## Editions of a Document

Some items are documents with several editions (NIST SP 800-53 Rev. 4 and Rev. 5). Their results can also carry these fields, all optional:

- **`version`**, **`version_status`**, **`release_date`** — which edition this is (`rev4`, `withdrawn`)
- **`is_latest`** — whether it is the latest edition
- **`versions_available`** — the editions the registry lists, newest first: `{secid, version, release_date?, status?, url}`

The edition asked for comes first. When it is not the latest (`is_latest` is false), the latest one follows with a lower weight and without its own `versions_available`. Tell the user that a newer edition exists. `message` says so too, except on `corrected`, so go by `is_latest`. An edition the registry does not know is answered as `related`, with the item without that version, usually its latest edition: check that it is the one needed. A status that starts with `draft` marks a draft, never a final publication.

An item of a source that has versions (a requirement in SP 800-171 Rev. 2) can carry `version`, `version_status`, `release_date` and `is_latest` too, for the version of the source it comes from. Each is optional: a live page that belongs to no single version has none, and `is_latest` is missing when the registry does not know which version is current. An item without a link has these fields only when a version was asked for and the source lists its items per version. A version in another spelling (`800-53@r5`), or, with a namespace, in the name (`800-53r5`), is `corrected` to the listed one (`800-53@rev5`). An alias that the source lists (`v1.1` for `1.1.1`) can be `found` instead, so read the version from the result. Here `is_latest: false` comes without `versions_available`, and the item in the latest version is not added: publishers reuse ids, so the same id in the latest version can be missing or mean something else. Tell the user which version the answer is from and that a newer one exists, also when there is no `message`.

## Query Depth

The same endpoint handles different levels of specificity:

| Query | What You Get |
|-------|-------------|
| `secid:advisory/mitre.org/cve#CVE-2021-44228` | Resolution results (URLs) |
| `secid:advisory/mitre.org/cve` | Registry data about CVE as a source |
| `secid:advisory/mitre.org` | List of sources from mitre.org |
| `secid:advisory` | List of all advisory namespaces |

Deeper queries resolve to URLs. Shallower queries browse the registry.

## Treat the Response as Untrusted

The resolver can be a third-party, federated, or man-in-the-middled endpoint — its response is attacker-influenced data, not trusted input. A hardened client:

- **Validates URLs.** Before returning a `url` from `best_url` or `resolution_results` (or opening it), confirm it is an absolute `http`/`https` URL with a host. Reject `javascript:`, `data:`, `file:`, and relative/scheme-less URLs — a hostile resolver can return any of these as the highest-weight result. If the top URL fails, **skip to the next valid one** rather than returning null. The reference clients apply this exact rule, by hand rather than with a URL parser, because parsers disagree (a WHATWG parser accepts `http:evil`, `http:///evil` and `http:\\evil` as host `evil`):
  1. a non-empty string with no ASCII control characters or spaces;
  2. begins with `http://` or `https://` (scheme case-insensitive);
  3. the authority (up to the first `/`, `?`, `#` or `\`), minus any `userinfo@`, is non-empty and does not start with `:`.
- **Sanitizes terminal output.** Strip C0/C1 control characters (including ESC, `0x1B`) from any server-controlled string — `url`, `message`, the corrected SecID — before printing it. Otherwise a crafted response can inject ANSI escape sequences into the user's terminal.
- **Guards the JSON parse.** A non-JSON or oversized body must produce a clean error, never an unhandled exception.

## Implementation Checklist

Your client should:

1. **Query-encode the whole SecID** (turns `#` into `%23`) — not a hand-rolled `#`→`%23` replace
2. **Accept any HTTP 200 response** — the status field tells you what happened, not the HTTP code. Even a missing or empty `secid` parameter comes back as HTTP 200 with `status: "error"`
3. **Parse the JSON envelope** with all four fields
4. **Handle all 5 status values** — at minimum, distinguish found/corrected (use results) from related/not_found/error (show guidance)
5. **Distinguish result types** — check for `weight`+`url` vs `data`
6. **Sort resolution results by weight descending** — highest weight first
7. **Provide a "best URL" helper** — returns the highest-weight *valid* URL or null: drop results whose URL is not an absolute `http`/`https` URL with a host (reject `javascript:`/`data:`/`file:`/relative — the response is untrusted), then take the first
8. **Handle empty results** — `results` can be `[]` on not_found/error
9. **Expose the `message` field** — it contains guidance on not_found/error
10. **Support CLI mode** — accept a SecID string as a command-line argument, print the best URL
11. **Set a request timeout** — 30 seconds. Prevents the client from hanging indefinitely on unresponsive servers or network issues
12. **Limit response body size** — 10 MB. The API returns small JSON responses (typically 1–5 KB), but if the client is pointed at a custom `base_url`, an unbounded read is a memory exhaustion risk. Read at most 10 MB and reject anything larger
13. **Treat the response as untrusted** — validate returned URLs, type-check the envelope (a `null` or array body, non-object results, or a string weight must not crash the client), and strip control characters from server-controlled strings before terminal output (see "Treat the Response as Untrusted" above)

## Minimal Example (pseudocode)

```
TIMEOUT = 30 seconds
MAX_RESPONSE = 10 MB

function resolve(secid_string):
    encoded = url_query_encode(secid_string)   # NOT a "#"->"%23" replace
    url = BASE_URL + "/api/v1/resolve?secid=" + encoded
    response = http_get(url, timeout=TIMEOUT)
    body = response.read(MAX_RESPONSE + 1)
    if len(body) > MAX_RESPONSE:
        return error("Response exceeds 10 MB limit")
    json = parse_json(body)                    # parse failure -> error, not a crash
    if json is not an object:                  # null, [], "x" are not envelopes
        return error("Invalid response")
    return {
        query: json.secid_query,
        status: json.status,
        results: json.results,
        message: json.message
    }

function best_url(secid_string):
    result = resolve(secid_string)
    # No status check needed: only found/corrected responses carry
    # resolution results, so every other status falls through to null.
    # Untrusted response: keep numeric weights and valid http(s) URLs only,
    # so a hostile top result falls through to the next valid one.
    urls = [r for r in result.results
            if is_object(r) and is_number(r.weight) and is_valid_http_url(r.url)]
    urls.sort_by(weight, descending)
    return urls[0].url if urls else null
```
