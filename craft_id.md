Craft IDs
=========

Craft IDs are the format of our primary and foreign keys for databases and APIs. They take inspiration from a variety of sources: the KSUID spec, the ULID spec, Stripe-style identifiers, and more.

- KSUID: https://github.com/segmentio/ksuid
- ULID: https://github.com/ulid/spec
- Stipe-style IDs: https://clerk.com/blog/generating-sortable-stripe-like-ids-with-segment-ksuids
- Comparison: https://ksuid.net/compare/ksuid-vs-ulid

# Visual breakdown

(SVG graphic todo, similar to the one on the pages above)

# Rationale

- Prefixes make it easy to detect which systems are involved in logs, and make debugging much easier.

# Requirements

- All database ids or tokens should have a prefix
-

# Examples

- TODO


