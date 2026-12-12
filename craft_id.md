# Craft IDs

Use `<resource>_<body>` for database keys and API resource IDs. Keep the full ID when referring to a record from a foreign key, URL or event. Clients should treat the value as an opaque string.

![An example user ID split into the usr_ prefix, a 10-character ULID timestamp and 16 characters of randomness.](assets/craft-id.svg)

## Why a Stripe-style prefix?

Choose one short, stable lowercase name per resource type. Use the same prefix wherever that resource appears. [Stripe's object ID design](https://dev.to/stripe/designing-apis-for-humans-object-ids-3o5a)

- **Debugging.** In a failed export event, `proj_` points support to the source project and `job_` points to the worker run. Either value is recognizable even after someone copies it out of the log.
- **Validation.** If a caller passes a `usr_` ID to `/projects/{id}`, the server can report “expected a project ID” before querying the database. Check the caller's permission separately.
- **Stable references.** A project's owner field carries the user's `usr_` ID. Naming the prefix for the resource lets the same value work in owner, author and collaborator fields.

## Choose a body format

Choose one layout per resource type. Both put the timestamp first and allow independent generators to mint IDs.

| Layout | Timestamp | Entropy | Craft body |
| --- | --- | --- | --- |
| [ULID](https://github.com/ulid/spec) | 48-bit Unix time in milliseconds | 80 bits | 26 characters, first digit `0`–`7` |
| [KSUID](https://github.com/segmentio/ksuid) | 32-bit seconds since Unix second 1,400,000,000 | 128 bits | 32 characters |

Choose ULID for millisecond precision and a shorter ID. Choose KSUID when you want 128 bits of entropy and second precision is sufficient. Generate randomness with a cryptographically secure source.

**Always encode the body in Crockford Base32.** Read the layout's complete binary value as a big-endian unsigned integer, encode it most-significant digit first, and left-pad with `0` to the width above. Emit uppercase `0123456789ABCDEFGHJKMNPQRSTVWXYZ`, without separators or a checksum. KSUID libraries commonly print Base62 by default, so pass their 20 raw bytes to the Craft encoder. [Crockford Base32](https://www.crockford.com/base32.html)

Validate the expected prefix, width, alphabet and ULID leading digit on input. Within one prefix and layout, bytewise string order groups IDs by generation time. IDs from the same clock tick can sort in either order.

## 15 fictional IDs

| ULID body | KSUID body |
| --- | --- |
| `usr_01JGFJJZ3VFVJC7V0B9VHVKZBP` | `job_2G13F22YHJCG483TZBNQ28231HC5MH2Z` |
| `org_01JGFJJZ3WX1YB8Q05NMW9TP4G` | `render_2G13F2C8E9RD1JY5C2QKBW9JDNAYKPYW` |
| `team_01JGFJJZ3XSA5J5M6VGEH2VCB3` | `batch_2G13F2JBP97FS5J1NZ2XXMEAEZNBPVHF` |
| `proj_01JGFJJZ3YWWY04EHEHT8396XM` | `evt_2G13F2XG9W02PVDZYK8NGZ8CVJWNR6Y9` |
| `file_01JGFJJZ3Z7EE3B3SPY2HHPTPK` | `export_2G13F36MDBQ0HK29YV8YPGC01GEPQAT5` |
| `asset_01JGFJJZ40TP9RDR5E8DF2JBXY` | `hook_2G13F38690MRPJ5Y0CCSC9VTWHS12PJ6` |
| `doc_01JGFJJZ412EEN8JW23C9YQTGM` | `run_2G13F3NCQ8JN2880Z05NDZ1WSMACCPZ5` |
| `rev_01JGFJJZ42T7KNNJKNG5AEW8A7` | |
