# API reference

DD's data is available through a public, read-only JSON API. It's the same API the website uses.

> **Status:** early and evolving. Response shapes may change as the data model grows. If you're building on it, tell us so we can give you notice of changes.

**Machine-readable spec:** [openapi.yaml](https://democracydistributed.com/openapi.yaml) (OpenAPI 3). It lives in the web app repository and is the source of truth for this page. AI tools can find it through the site's [llms.txt](https://democracydistributed.com/llms.txt).

## Basics

**Base URL**

```
https://democracydistributed.com
```

- Gateway reads are under `/api/gateway/…`. Suggestions, activity and images come from the site's own routes under `/api/…`.
- From a server or script you can also call the gateway directly at `https://app.democracydistributed.com/api/gateway/…` with the same path. Browsers can't: its CORS headers are misconfigured, so browsers block the response. That's why the site proxies it.
- All requests are `GET`. No key or sign-in is needed.
- All responses are JSON, except the image routes.
- IDs are long numeric strings, e.g. `406019364987666433` (City of Toronto).
- A field with no data is usually `null`, but some fields can be missing.
- A few gateway endpoints (`/item`, `/project`, `/people`, `/pilot/counts`) may return the JSON as a string. If the body parses to a string, parse it again.

## Endpoints

**Gateway** (prefix `/api/gateway`)

| Endpoint | Returns | Parameters |
|---|---|---|
| `GET /orgs` | All publicly listed organizations | none |
| `GET /org` | One organization's details | `orgId` |
| `GET /sankey` | An organization's revenue and spending, as a nested tree | `orgId` |
| `GET /ledger` | One ledger entry (a single payment or receipt) | `ledgerId` |
| `GET /trace` | The accountability chain behind one ledger entry | `ledgerId` |
| `GET /constitution` | One constitution or legal-basis record | `id` |
| `GET /items` | An organization's decisions (proposals) | `orgId` |
| `GET /item` | One decision, with what it traces from and leads to | `itemId` |
| `GET /projects` | An organization's projects and their open tasks | `orgId` |
| `GET /project` | One project, with its authorizing decision and spending | `projectId` |
| `GET /people` | An organization's officials, members and departments | `orgId`, optional `limit` |
| `GET /pilot/counts` | Pilot totals: organizations and volunteers | none |

**Site routes**

| Endpoint | Returns | Parameters |
|---|---|---|
| `GET /api/suggestions` | An organization's suggestions, newest first (up to 500) | `orgId` |
| `GET /api/suggestions/teams` | An organization's top-level teams | `orgId` |
| `GET /api/activity` | Meetings, agendas and decisions | `orgId` |
| `GET /api/reactions/summary` | Reactions to one budget category | `orgId`, `relatedTo`, optional `year` |
| `GET /api/item-panel/{itemId}` | One decision plus its description as formatted HTML | none |
| `GET /api/item-image/{itemId}/{n}` | Picture number `n` attached to a decision | none |
| `GET /api/org-image/{id}` | An organization's logo, by its `coverPhoto` ID | none |

The full parameters and response fields for each are in the [spec](https://democracydistributed.com/openapi.yaml).

## Examples

### `GET /org`

```
GET https://democracydistributed.com/api/gateway/org?orgId=388481829130272769
```

```json
{
  "orgId": "388481829130272769",
  "name": "Riverdale Community Board",
  "type": "Community Board",
  "subType": null,
  "jurisdiction": "Toronto, ON",
  "description": "A volunteer-run board managing parks and community services in Riverdale.",
  "status": "Active",
  "website": null
}
```

*Sample data for illustration.*

### `GET /sankey`

Returns `revenue_data` and `spending_data` as trees. Each level follows the organization's budget categories. The deepest level holds individual entries:

```json
{
  "org": "Riverdale Community Board",
  "revenue": 143000,
  "spending": 52000,
  "revenue_data": {
    "name": "Revenue",
    "children": [
      { "name": "…", "children": [
        { "name": "…", "amount": 8200, "transactionID": "TXN-001", "ledgerID": "LDG-001", "hasChain": false }
      ]}
    ]
  },
  "spending_data": { "name": "Spending", "children": ["…same shape…"] }
}
```

- `hasChain: true` means the entry has a linked decision chain, which you can look up with `/trace?ledgerId=` and the entry's `ledgerID`.
- Empty categories are left out.

### `GET /trace`

```
GET https://democracydistributed.com/api/gateway/trace?ledgerId=490999320024186999
```

```json
{
  "hasChain": true,
  "transactionId": "TXN-0042",
  "legalBasis": "Parks By-law 2024-12",
  "chain": {
    "suggestion": { "count": 1, "previewSubject": "The path on the east side of Riverdale Park is deteriorating." },
    "item": { "id": "490999320024180001", "number": "IM-12", "subject": "Authorize tender for park path resurfacing" },
    "vote": { "outcome": "Passed" },
    "project": { "id": "490999320024180002", "name": "Park Path Resurfacing", "status": "In Progress" },
    "legalBasis": { "id": "490999320024180003", "name": "Parks By-law", "type": "By-law", "number": "2024-12", "status": "In force" }
  }
}
```

*Sample data for illustration.*

- `chain` is `null` when nothing has been linked yet.
- Any single link can be missing or `null`. That's a gap a contributor can fill.
- A **partial chain** is common: a payment linked to a project, but not yet to the decision that authorized it.

### `GET /people`

Returns two lists:

- `officials`: roles in the real-world organization. Each row has a `status`:
  - `recorded`: we know who holds the role
  - `holder_not_recorded`: the role exists, but the holder is unknown
  - `role_not_recorded`: the person is known, but their role isn't
- `members`: people who have joined the organization on DD

It also includes `counts` for totals. Use `limit` to cap the officials list.

### `GET /api/suggestions`

```
GET https://democracydistributed.com/api/suggestions?orgId=406019364987666433
```

```json
{
  "suggestions": [
    {
      "suggestionId": "517242478890516481",
      "ref": "SUG-01",
      "subject": "Parks budget total",
      "text": "The 2024 parks budget total doesn't match the city's published figure.",
      "category": "This data looks wrong",
      "department": null,
      "status": "New",
      "score": 3,
      "myVote": null,
      "anonymous": false,
      "author": "riverdale_rae",
      "createdAt": "2026-10-09T18:22:41Z",
      "updatedAt": null
    }
  ],
  "total": 1
}
```

*Sample data for illustration.*

- `author` is the member's public handle, or a label like `anon_7f3a9c` for anonymous suggestions. Email addresses are never included.
- `text` is plain text.
- `myVote` is your own vote, so it's `null` unless you're the caller who voted.
- Older suggestions may have `null` for `category`, `status` and `author`.
- How to leave one: see [Suggestions and feedback](../contribute/suggestions-and-feedback.md).

## Planned

- Revenue-side trace: linking tax and fee revenue to the by-law that authorizes it
- Year filtering on `/sankey`

**Questions or ideas?** See [Get involved](../contribute/get-involved.md).
