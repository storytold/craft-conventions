# Craft IDs

Craft IDs are the prefixed strings we use for database primary keys, foreign keys, and API resource IDs.

![A lowercase Craft ID with user_ as its prefix, followed by a 10-character timestamp and 16 characters of randomness.](assets/craft-id.svg)

## Anatomy of a Craft ID

| Part | In the diagram | Purpose |
| --- | --- | --- |
| Resource prefix | `user_` | Tells a person reading the ID that it refers to a user. The final underscore marks where the alphanumeric body begins, even for a multiword prefix such as `render_job_`. |
| Timestamp | `01jgfjjz3v` | Records the millisecond the issuer minted this example. Putting time first in the body lets IDs from different ticks sort by generation time within this format. |
| Randomness | `fvjc7v0b9vhvkzbp` | Gives IDs minted in the same millisecond independent values. With enough random bits, separate workers can issue IDs with low collision risk without coordinating a counter. |

## Why the format works

- **Easily spot IDs in log lines.** In an ArtCraft generation trace, `jinf_` identifies the inference job and `m_` identifies its output media file. You know what these are in raw logs, and either value still carries that clue when pasted into a ticket. These are human-/SRE-first IDs.
- **Filter.** An operator can search for `render_job_` to find render jobs. It makes it easy to tail logs for certain events or entities, and you couldn't do that easily with a numeric ID.
- **Redact.** It's easy to set redaction rules for `secret_key_` in various systems.
- **Copy the whole ID.** In browsers and terminals on Windows, macOS and Linux, a double-click on a Craft ID typically highlights the whole string, ready to copy. Ordinary word selection keeps letters, digits and underscores together. A dash often creates a word boundary and leaves only part of the ID highlighted. For example, try to use a single or double click to highlight craft ID `user_01jgfjjz3vfvjc7v0b9vhvkzbp` vs. UUID `a67dc480-93fe-4b21-8db5-e9caf701263d`.
- **Group database keys by time.** With the same prefix, alphabet and fixed-width layout, bytewise ordering puts earlier clock ticks first. IDs issued in the same tick can appear in any order. Use an explicit time field for queries that span formats.

## Using an ID from an API

**API callers must treat every ID and token as an opaque, case-sensitive string.** Store and pass the whole value verbatim. Its prefix, format and length may change for newly issued values.

Pass `user_id` straight to the users endpoint, even when its prefix is unfamiliar. Never validate, route or authorize a request based on an ID or token prefix. Read resource type and creation time from the API's documented fields. Describe IDs as opaque strings in SDKs and schemas, and use variable-length storage so longer values round-trip intact.

## 15 fictional IDs

| Timestamp layout | Body alphabet | Full ID |
| --- | --- | --- |
| ULID | Crockford lower | `user_01jgfjjz3vfvjc7v0b9vhvkzbp` |
| ULID | Crockford lower | `proj_01jgfjjz3ywwy04eheht8396xm` |
| ULID | Crockford lower | `doc_01jgfjjz412een8jw23c9yqtgm` |
| ULID | Crockford upper | `org_01JGFJJZ3WX1YB8Q05NMW9TP4G` |
| ULID | Crockford upper | `file_01JGFJJZ3Z7EE3B3SPY2HHPTPK` |
| ULID | Crockford upper | `rev_01JGFJJZ42T7KNNJKNG5AEW8A7` |
| ULID | Base62 | `team_02ygPqz7Z9WQVHZQuPXljv` |
| ULID | Base62 | `asset_02ygPqz7rXoNX82b3kTOZC` |
| KSUID | Crockford lower | `job_2g13f22yhjcg483tzbnq28231hc5mh2z` |
| KSUID | Crockford lower | `evt_2g13f2xg9w02pvdzyk8ngz8cvjwnr6y9` |
| KSUID | Crockford lower | `run_2g13f3ncq8jn2880z05ndz1wsmaccpz5` |
| KSUID | Crockford upper | `render_job_2G13F2C8E9RD1JY5C2QKBW9JDNAYKPYW` |
| KSUID | Crockford upper | `export_2G13F36MDBQ0HK29YV8YPGC01GEPQAT5` |
| KSUID | Base62 | `batch_2r0IYALlkmjtAW93YFMaPqyCW2J` |
| KSUID | Base62 | `hook_2r0IYVbyshBUxlMgTKBhNfwTDTq` |

## Choosing a format for new IDs

1. **Register the prefix.** Keep a registry per app. Across apps, `user_` is reserved for users. Record the resource, layouts and alphabet, and keep retired prefixes reserved. [ArtCraft prefix registry](https://github.com/storytold/artcraft-services/blob/main/crates/schema/public/tokens/src/prefixes.rs)
2. **Choose time resolution and entropy.** ULID provides milliseconds and 80 random bits. KSUID provides seconds and 128 random bits. As issuance grows, a service may adopt a custom layout with more randomness. The prefix adds length but contributes no entropy. Craft sets no universal body or total ID length.
3. **Choose the alphabet.** Lowercase or uppercase Crockford Base32 avoids easily confused letters. Mixed-case Base62 produces a shorter body. Preserve case in storage and indexes, since `A` and `a` represent different Base62 digits.

**Optional origin metadata.** In rare cases, an active-active service with strict availability targets may reserve bits from the timestamp or randomness to identify the issuing data center or cluster. For example, 4 bits of an 80-bit random field can distinguish 16 clusters, leaving 76 random bits per cluster per clock tick. Repurposing timestamp bits can reduce precision or range and affect sort order. Record the custom layout in the issuer’s registry. API callers still treat the entire ID as opaque.

### Characters for newly issued IDs

| Part | Rule |
| --- | --- |
| Prefix | Start with a lowercase ASCII letter. Use lowercase ASCII letters and digits, with optional underscores between words. End with one underscore, as in `user_` or `render_job_`. |
| Body | Use only ASCII letters and digits from the registered alphabet. Underscores belong exclusively to the prefix. |
| Whole ID | Reject dashes, periods, spaces and all other punctuation except the prefix underscores. |

If the issuing service parses its own IDs, split at the **last underscore** and validate against the formats that service has issued. Before switching generators, make sure stored IDs and links still resolve alongside newly issued IDs.

### Standard body formats

| Binary layout | Timestamp field | Crockford Base32 body | Base62 body |
| --- | --- | --- | --- |
| [ULID](https://github.com/ulid/spec) · 128 bits | 48-bit Unix milliseconds | 26 characters | 22 characters |
| [KSUID](https://github.com/segmentio/ksuid) · 160 bits | 32-bit seconds since Unix second 1,400,000,000 | 32 characters | 27 characters |

Place the timestamp before the cryptographically generated random bits. Encode the complete value as a big-endian unsigned integer and left-pad with `0` to the listed width. Standard ULID text uses Crockford Base32. Standard KSUID text uses Base62. The other two pairings are Craft encodings of the same binary layouts.

Crockford digits in value order are `0123456789abcdefghjkmnpqrstvwxyz`, or their uppercase equivalents. Base62 digits in value order are `0–9`, then `A–Z`, then `a–z`. [Crockford alphabet](https://www.crockford.com/base32.html) · [KSUID Base62 alphabet](https://github.com/segmentio/ksuid/blob/master/base62.go)

Existing formats keep their original parser. For example, ArtCraft's `MediaFileToken` uses 32 characters for the entire ID, including its `m_` prefix. [MediaFileToken](https://github.com/storytold/artcraft-services/blob/main/crates/schema/public/tokens/src/tokens/media_files.rs)

## Further reading

- Why a type prefix helps someone reading a log or API response. [Designing APIs for humans: Object IDs](https://dev.to/4thzoa/designing-apis-for-humans-object-ids-3o5a)
- How Clerk pairs a Stripe-style prefix with a sortable body. [Generating sortable Stripe-like IDs with Segment's KSUIDs](https://clerk.com/blog/generating-sortable-stripe-like-ids-with-segment-ksuids)
- How timestamp precision, randomness and encoded length differ. [KSUID vs ULID](https://ksuid.net/compare/ksuid-vs-ulid)
- Binary layouts and standard text representations. [ULID specification](https://github.com/ulid/spec) · [Segment's KSUID reference implementation](https://github.com/segmentio/ksuid)
- Digit alphabets and their ordering. [Crockford Base32](https://www.crockford.com/base32.html) · [KSUID Base62 encoder](https://github.com/segmentio/ksuid/blob/master/base62.go)
- How ArtCraft assigns prefixes and generates typed IDs. [Prefix registry](https://github.com/storytold/artcraft-services/blob/main/crates/schema/public/tokens/src/prefixes.rs) · [MediaFileToken](https://github.com/storytold/artcraft-services/blob/main/crates/schema/public/tokens/src/tokens/media_files.rs) · [Token generator](https://github.com/storytold/artcraft-services/blob/main/crates/schema/public/tokens/src/macros/impl_crockford_generator.rs)
