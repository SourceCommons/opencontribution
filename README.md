# Open Contribution Standard (OCS)

**Version 0.1 (draft).** Version 1.0 is planned for 2027.

The Open Contribution Standard is a simple way to record who contributes to an initiative, to prove it, and to let partners reward it.

- A network (the **initiative**) recognizes the organizations that contribute to it.
- Each contribution gets a public **certificate** with a short code and a signed badge.
- A partner publishes an **offer** for the contributors of the initiatives that approve it.
- Anyone can check, with one request, whether a certificate gives access to an offer today.

The standard is a data schema ([`schema/ocs.schema.json`](schema/ocs.schema.json)) and a small read-only HTTP API. Badges follow [Open Badges 3.0](https://www.imsglobal.org/spec/ob/v3p0/), so they work in existing badge wallets.

[Contribase](https://contribase.com) is the reference implementation.

## Contents

1. [Concepts](#1-concepts)
2. [Data schema](#2-data-schema)
3. [API](#3-api)
4. [Signed badges](#4-signed-badges)
5. [Rules](#5-rules)
6. [Versioning](#6-versioning)
7. [Implementations](#7-implementations)

The key words MUST, MUST NOT, SHOULD and MAY are used as in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

## 1. Concepts

| Object | What it is |
| --- | --- |
| **Organization** | A company, non-profit, school, city or group. It runs initiatives, contributes to them, or offers benefits. |
| **Initiative** | A network, coalition, working group, event series or project, run by one organization (its steward). |
| **Contribution** | The fact that an organization contributed to an initiative in a given year, in a given way, at a given level. |
| **Certificate** | The public view of one contribution, found by its code. |
| **Badge** | The name an initiative gives to a level, such as "Founding member". Each badge has one standard level. |
| **Offer** | A benefit from a provider (a discount, free access, a seat) for the contributors of approved initiatives. |
| **Approval** | An initiative's yes or no for one offer. Without approval, its contributors do not get the offer. |

```
Organization ──runs──▶ Initiative ◀──approves── Offer ◀──publishes── Organization (provider)
                          │
                          ▼
Organization ◀──for── Contribution ──shown as──▶ Certificate ──signed as──▶ Open Badge
```

## 2. Data schema

All objects are JSON. Dates are ISO 8601 (`2026-12-31`), times are UTC (`2026-12-06T14:00:00Z`). Identifiers are UUIDs unless stated otherwise. Clients MUST ignore fields they do not know.

The full JSON Schema is in [`schema/ocs.schema.json`](schema/ocs.schema.json). Examples are in [`examples/`](examples/).

### Organization

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `id` | uuid | yes | |
| `name` | string | yes | 1 to 120 characters |
| `url` | https URL | no | Its website |
| `domains` | string[] | no | Email domains the organization has verified, such as `agency-b.example` |
| `country` | string | no | ISO 3166-1 alpha-2, such as `CA` |
| `logo` | https URL | no | Square image |

### Initiative

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `id` | uuid | yes | |
| `name` | string | yes | 1 to 120 characters |
| `url` | https URL | yes | Its public page |
| `steward` | Organization | yes | The organization that runs it and issues its certificates |
| `description` | string | no | At most 500 characters |

### Contribution

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `id` | uuid | yes | |
| `initiative` | Initiative | yes | |
| `contributor` | Organization | yes | |
| `type` | enum | yes | See [types](#contribution-types) |
| `level` | enum | yes | `biggest`, `top` or `contributor`, from highest to lowest |
| `badge` | Badge | no | The initiative's own name for this level |
| `year` | integer | yes | 2000 to 2100 |
| `status` | enum | yes | `active` or `revoked` |
| `issuedAt` | date-time | yes | |

#### Contribution types

| Value | Name |
| --- | --- |
| `participant` | Participant |
| `active_contributor` | Active contributor |
| `open_source` | Open source contributor |
| `open_data` | Open data provider |
| `financial_supporter` | Financial supporter |
| `major_sponsor` | Major sponsor |
| `power_user` | Power user |
| `cosignatory` | Cosignatory |
| `member` | Member |
| `advocate` | Advocate |
| `first_adopter` | First adopter |

#### Levels

| Value | Standard name |
| --- | --- |
| `biggest` | Lead contributor |
| `top` | Key contributor |
| `contributor` | Contributor |

An initiative MAY rename a level with a badge. Without a badge, implementations use the standard name.

### Badge

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `id` | uuid | yes | |
| `name` | string | yes | 1 to 80 characters, unique within the initiative |
| `level` | enum | yes | `biggest`, `top` or `contributor` |
| `description` | string | no | At most 300 characters |

### Certificate

The public view of an active contribution.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `code` | string | yes | 16 lowercase hexadecimal characters, such as `3f9a0c41d27be865` |
| `url` | https URL | yes | Its public page |
| `contribution` | Contribution | yes | Always `status: active`: a revoked contribution has no certificate |
| `badgeUrl` | https URL | yes | Where to download the signed badge ([section 4](#4-signed-badges)) |
| `offers` | OfferSummary[] | no | Offers the contributor can claim today |

### Offer

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `id` | uuid | yes | |
| `provider` | Organization | yes | Who gives the benefit |
| `sponsor` | Organization | no | Who pays for it, when it is not the provider |
| `title` | string | yes | 1 to 120 characters, such as "30% off the annual membership" |
| `details` | string | no | At most 1,000 characters |
| `delivery` | enum | yes | `code` (one code per claim), `link` (a page of the provider) or `contact` (an email address) |
| `link` | https URL | if `delivery` is `link` | |
| `contact` | email | if `delivery` is `contact` | |
| `startsOn` | date | yes | |
| `endsOn` | date or null | no | Null means open-ended |
| `quota` | integer or null | no | Most claims allowed. Null means no limit. |
| `status` | enum | yes | `draft`, `active` or `ended` |
| `eligibility` | Eligibility | yes | Who can get it |

### Eligibility

A contribution gives access to an offer when **all** the conditions are true.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `initiatives` | uuid[] | yes | The initiatives the offer is made for. Only those that approved it count. |
| `minLevel` | enum | yes | Lowest level allowed. `contributor` means every level. |
| `type` | enum | no | Only this contribution type |
| `year` | integer | no | Only contributions of this year |
| `minInitiatives` | integer | yes | In how many of the approved initiatives the same organization must contribute, 1 to 20. Default 1. |
| `wholeOrganization` | boolean | yes | When true, anyone with an email address on one of the contributor's verified `domains` can get the offer. Default false. |

### Approval

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `offer` | uuid | yes | |
| `initiative` | uuid | yes | |
| `status` | enum | yes | `waiting`, `approved` or `declined` |
| `decidedAt` | date-time | no | |

### OfferSummary

What a certificate shows about an offer: `id`, `title`, `provider` (`name` and `url`) and `endsOn`. Codes, links and contact addresses MUST NOT appear on a certificate: they are given to the contributor when they claim the offer.

## 3. API

Read-only, JSON over HTTPS, no API key. Every response:

- allows any origin (`Access-Control-Allow-Origin: *`), so a partner can call it from its own website;
- is not cached (`Cache-Control: no-store`), so a revoked contribution stops working at once. The DID document (below) is the one exception.

Paths are relative to `{api}`, the base URL given in the discovery document.

### Discovery

```
GET /.well-known/ocs.json
```

```json
{
  "version": "0.1",
  "issuer": "did:web:contribase.com",
  "api": "https://contribase.com/api/v1"
}
```

The issuer's public key is published as a DID document at `/.well-known/did.json` ([did:web](https://w3c-ccg.github.io/did-method-web/)), with a `JsonWebKey2020` verification method listed in `assertionMethod`. This document MAY be cached for up to one hour.

### Check a certificate for an offer

The main call for partners: does this certificate give access to my offer today?

```
GET {api}/offers/{offerId}/certificates/{code}
```

```json
{ "valid": true, "until": "2026-12-31" }
```

- `valid` is `true` only if the offer is active, the certificate exists and is public, its initiative approved the offer, and all eligibility conditions are met.
- `until` is the last day the answer stays true, or `null` when open-ended.
- An unknown offer, an unknown code or a malformed value all return `{ "valid": false, "until": null }` with status `200`.
- `503` with `{ "error": "unavailable" }` when the service cannot answer. Treat it as "try again", never as `valid: false`.

### Download the signed badge

```
GET {api}/certificates/{code}/badge?lang=en
```

`200` with the badge as a compact VC-JWT ([section 4](#4-signed-badges)), as plain text (`Content-Type: text/plain`) and a `.jwt` file download. `lang` is optional and sets the language of names in the badge (default `en`). `404` when the code does not exist, or the contribution was revoked or is not public.

### Read a certificate

```
GET {api}/certificates/{code}
```

`200` with a [Certificate](#certificate). `404` when the code does not exist, or the contribution was revoked or is not public. Both cases answer the same way, so nobody can tell them apart.

### Check an email address for an offer

For offers with `wholeOrganization: true`.

```
POST {api}/offers/{offerId}/eligibility
Content-Type: application/json

{ "email": "alex@agency-b.example" }
```

```json
{ "valid": true, "until": "2026-12-31" }
```

The implementation reads the domain of the address, finds the organization that verified it, and applies the same rules as the certificate check. The address MUST NOT be stored or logged, and the answer MUST NOT say which organization or certificate matched.

## 4. Signed badges

Each certificate can be downloaded as an [Open Badges 3.0](https://www.imsglobal.org/spec/ob/v3p0/) credential, following the [W3C Verifiable Credentials Data Model 2.0](https://www.w3.org/TR/vc-data-model-2.0/). A decoded example is in [`examples/badge-payload.json`](examples/badge-payload.json).

- Format: compact JWT, signed with `RS256`. The header carries the public key (`jwk`).
- `iss`: the issuer's DID, such as `did:web:contribase.com`.
- `sub` and `vc.credentialSubject.id`: the certificate's page URL.
- `jti` and `vc.id`: a new `urn:uuid:` for each download.
- `nbf` and `vc.validFrom`: the time of download. Each download is a new credential, so a revoked contribution never gets a fresh one.
- `vc.credentialSubject.achievement.name`: the badge name, or the standard level name. `achievement.creator`: the initiative's steward.

**To verify a badge:** read the key from the issuer's `/.well-known/did.json`, check the JWT signature with it, then open the URL in `sub`. If the page answers `404`, the contribution was revoked.

## 5. Rules

1. **The steward decides.** Only the organization that runs an initiative issues, changes or revokes its contributions.
2. **Publish only what may be public.** A certificate is public only when the contributor agreed, or when its participation in the initiative is already public.
3. **Revocation is immediate.** A revoked contribution answers `404` and `valid: false` at once. Nothing is cached.
4. **Each initiative approves its offers.** An offer reaches the contributors of an initiative only after that initiative approves it.
5. **Partners never receive a list.** The API answers yes or no for one certificate or one address at a time. It never lists contributors, email addresses or certificates.
6. **No personal data in URLs.** Codes and identifiers only. Email addresses travel in a request body, never in a URL.
7. **Codes are secrets.** A certificate code is shared by its owner. Implementations MUST make codes hard to guess, never reuse them, and SHOULD limit repeated failed checks.

## 6. Versioning

- The version is in the discovery document and the major version in the API path (`/v1`).
- Within a major version, changes only add optional fields or new endpoints.
- Removing or renaming a field, or changing its meaning, needs a new major version.

## 7. Implementations

| Part | [Contribase](https://contribase.com) |
| --- | --- |
| Check a certificate for an offer | Live |
| Download the signed badge | Live |
| DID document (`/.well-known/did.json`) | Live |
| Discovery (`/.well-known/ocs.json`) | Not yet |
| Read a certificate (JSON) | Not yet, the certificate page is HTML |
| Check an email address for an offer | Not yet |

To add an implementation, open a pull request.

## License

[Apache License 2.0](LICENSE).
