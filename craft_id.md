# Craft IDs

A Craft ID is a resource prefix followed by an alphanumeric body. Store and pass the whole string in database keys, URLs and API responses. Clients can copy it verbatim.

![A lowercase Craft ID with user_ as its prefix, followed by a 10-character timestamp and 16 characters of randomness.](assets/craft-id.svg)

## Three choices for each resource

1. **Register the prefix in the app.** Record the resource, prefix, timestamp layout and alphabet together. Across all apps, **`user_` is reserved for users**. Use it for user records and references to them. An app can register its own prefixes for other resources, such as `render_job_`. Keep retired prefixes in the registry so a saved ID keeps its meaning.
2. **Choose the timestamp resolution.** Use the **ULID layout** for milliseconds and 80 bits of randomness. Use the **KSUID layout** for seconds and 128 bits of randomness. Keep the choice stable for that prefix.
3. **Choose the body alphabet.** For an all-lowercase ID like the one above, use **lowercase Crockford Base32**. **Uppercase Crockford Base32** gives the same width and value range. **Mixed-case Base62** is the shorter, non-Crockford option. Preserve the chosen case in URLs, database indexes and lookups. In Base62, `A` and `a` encode different values.

## Allowed characters

| Part | Rule |
| --- | --- |
| Prefix | Start with a lowercase ASCII letter. Use lowercase ASCII letters and digits, with optional underscores between words. End with one underscore, as in `user_` or `render_job_`. |
| Body | Use only ASCII letters and digits from the registered alphabet. Underscores belong exclusively to the prefix. |
| Whole ID | Reject dashes, periods, spaces and all other punctuation except the prefix underscores. |

Split at the **last underscore**, then look up the complete prefix. Validate the body's alphabet, case, exact width and decoded range against that entry. A project endpoint can reject a `user_` ID before doing a database lookup.

## Body formats

| Binary layout | Timestamp field | Crockford Base32 body | Base62 body |
| --- | --- | --- | --- |
| [ULID](https://github.com/ulid/spec) · 128 bits | 48-bit Unix milliseconds | 26 characters | 22 characters |
| [KSUID](https://github.com/segmentio/ksuid) · 160 bits | 32-bit seconds since Unix second 1,400,000,000 | 32 characters | 27 characters |

Place the timestamp before the cryptographically generated random bits. Encode the complete value as a big-endian unsigned integer and left-pad with `0` to the listed width. Standard ULID text uses Crockford Base32. Standard KSUID text uses Base62. The other two pairings are Craft encodings of the same binary layouts.

Crockford digits in value order are `0123456789abcdefghjkmnpqrstvwxyz`, or their uppercase equivalents. Base62 digits in value order are `0–9`, then `A–Z`, then `a–z`. Within a prefix, bytewise sorting groups IDs by timestamp. IDs minted in the same tick can appear in any order. [Crockford alphabet](https://www.crockford.com/base32.html) · [KSUID Base62 alphabet](https://github.com/segmentio/ksuid/blob/master/base62.go)

## Benefits of a resource prefix

- **Spot IDs in logs.** In an ArtCraft generation trace, `jinf_` marks the inference job and `m_` marks its output media file. You can tell which resource failed even when a log line has no field labels.
- **Filter or redact by type.** Filter a trace for `render_job_` to follow render jobs. When sharing a support log, a redactor can match complete `user_` IDs and replace their bodies with `[redacted]`, keeping the resource type visible.
- **Copy and paste the whole ID.** Many editors on Windows, macOS and Linux treat letters, digits and underscores as one word. A double-click selects the entire ID for copying, while a dash often ends the selection early. In a UI with a **Copy ID** button, one click copies the full value.

ArtCraft keeps current and retired prefixes in one registry and tests for collisions. [ArtCraft prefix registry](https://github.com/storytold/artcraft-services/blob/main/crates/schema/public/tokens/src/prefixes.rs) · [Stripe's object ID design](https://dev.to/4thzoa/designing-apis-for-humans-object-ids-3o5a)

Existing formats keep their original parser. For example, ArtCraft's `MediaFileToken` has a random lowercase suffix and a total length of 32 characters, including `m_`. Only apply the timestamped widths above to resources registered with those layouts. [MediaFileToken](https://github.com/storytold/artcraft-services/blob/main/crates/schema/public/tokens/src/tokens/media_files.rs)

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

## Further reading

- Why a type prefix helps someone reading a log or API response. [Designing APIs for humans: Object IDs](https://dev.to/4thzoa/designing-apis-for-humans-object-ids-3o5a)
- How Clerk pairs a Stripe-style prefix with a sortable body. [Generating sortable Stripe-like IDs with Segment's KSUIDs](https://clerk.com/blog/generating-sortable-stripe-like-ids-with-segment-ksuids)
- How timestamp precision, randomness and encoded length differ. [KSUID vs ULID](https://ksuid.net/compare/ksuid-vs-ulid)
- Binary layouts and standard text representations. [ULID specification](https://github.com/ulid/spec) · [Segment's KSUID reference implementation](https://github.com/segmentio/ksuid)
- Digit alphabets and their ordering. [Crockford Base32](https://www.crockford.com/base32.html) · [KSUID Base62 encoder](https://github.com/segmentio/ksuid/blob/master/base62.go)
- How ArtCraft assigns prefixes and generates typed IDs. [Prefix registry](https://github.com/storytold/artcraft-services/blob/main/crates/schema/public/tokens/src/prefixes.rs) · [MediaFileToken](https://github.com/storytold/artcraft-services/blob/main/crates/schema/public/tokens/src/tokens/media_files.rs) · [Token generator](https://github.com/storytold/artcraft-services/blob/main/crates/schema/public/tokens/src/macros/impl_crockford_generator.rs)
