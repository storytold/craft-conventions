# Repository and language choices

## Where should this change live?

| Change | Put it here |
| --- | --- |
| A feature specific to one app | The app's repository, alongside the feature it extends. For example, a new ArtCraft desktop menu belongs in `artcraft`. |
| An ArtCraft API endpoint, database query or background job | `artcraft-services`, with the component that owns the data or runs the job. Keep the client change in the consuming app. |
| A Rust library needed by two or more Craft apps | Consider `craft-libs` when keeping copies in sync would cost more than sharing the crate. Keep UI and product decisions in each app. |

A file decoder is a good boundary. Two apps can share the same decoder and fixtures while each decides how to present an import error. Check the [Craft Apps repository index](https://github.com/storytold/craftrules/blob/main/APPS.md) and [shared-library guide](https://github.com/storytold/craftrules/blob/main/standards/shared-libraries.md) before starting a new crate.

## Which language?

- Build new web services in Rust. Prefer Rust for native code where the platform supports it. Keep any required C or C++ interop behind a small Rust interface.
- Prefer TypeScript for web UI and tooling that runs in a JavaScript environment. Give API requests and responses explicit types at the client boundary.
- Extend existing components in their established language. A feature request alone is rarely a reason to port a working component.
