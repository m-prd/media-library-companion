# Media Library Companion

A proposed local-first companion for [Immich](https://immich.app/) that helps people organize screenshots and saved images. Independent community project. No affiliation with the Immich team.

**Status** — Design and evaluation. There is no installable release yet. Please use synthetic examples in all contributions.

[Roadmap and release criteria](ROADMAP.md) · [Compatibility study](EVALUATION.md)

## The problem

A screenshot of a train timetable might belong to both a trip and a transit collection. You may also want to keep some topics searchable on demand while keeping them out of everyday browsing. The goal is one original, several ways to find it, and control over what resurfaces.

## First experiment

Run [the compatibility study](EVALUATION.md) against an unmodified [Immich v4.0.0](https://immich.app/blog/v4.0.0-release) installation and its documented API. Preserve working features upstream. Prototype only gaps demonstrated by the study.

Start with a single question. Can a topic stay available for deliberate browsing without showing up unexpectedly? Compare native bulk tags and child-tag workflow filters with the behavior below. Test the stock web app and any companion view separately. Filtering one client cannot guarantee what another client displays.

## Design goals

- Keep original files readable in ordinary folders. Preserve identity through renames and distinguish identical copies.
- Support a small user-defined tag vocabulary. Offer suggestions without changing confirmed tags.
- Let people quiet a single item, tag or category. Hidden views do not encrypt files.
- Keep processing local. No cloud fallback for personal media.
- Evaluate portable XMP keywords and local visual search. Treat face grouping as optional.

See [Contributing](CONTRIBUTING.md) for how to help and [Security](SECURITY.md) for reporting guidance.

## License

Original contributions are licensed under the [GNU Affero General Public License version 3 only](LICENSE) (SPDX `AGPL-3.0-only`). No Immich code, models or media are included.
