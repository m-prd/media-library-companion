# Immich compatibility study

Target [v4.0.0](https://github.com/immich-app/immich/releases/tag/v4.0.0) in a fresh disposable installation. Record the exact upstream version, platform and [API](https://docs.immich.app/api/) version. Use disposable storage and a separate test instance. Never connect to a personal library. Start with read-only access to the input folder.

## Synthetic collection

Generate 30 files from scratch. Use 10 text cards with invented phrases, 8 geometric scenes, 6 mixed cards, 3 byte-identical copies of earlier items and 3 files with colliding names in separate folders. Include PNG and JPEG. Assign a known ID and expected matches to each occurrence in a local manifest.

## First test · quiet topics in Immich 4.0

These are proposed tests, not compatibility claims. See the [release notes](https://immich.app/blog/v4.0.0-release), [tags guide](https://docs.immich.app/features/tags/) and [external library guide](https://docs.immich.app/features/libraries/).

1. Enable tags. Use the web bulk editor to tag cards 1–3 with Travel/Rail and card 4 with Travel. Add Design to card 2. Keep card 5 as a visible control. Confirm that removing and reapplying Travel/Rail preserves Design.
2. Check whether a workflow filter for Travel matches descendants. Test a newly tagged card and an already indexed card separately. Use a disposable test marker. Count matches before attempting any visibility changes.
3. Request Quiet for Travel and one unrelated item. For each client, inspect timeline, default search, covers, memories and related items. Check that mixed tags cannot accidentally surface card 2. Verify card 5 stays visible and all quiet items remain deliberately retrievable. Test an explicit item exception and restart. Record any unavailable control as a gap.
4. Distinguish rule matching from the visibility action. If only a companion view can suppress a result, document that scope. Never silently archive or change upstream assets to simulate Quiet.

## Integration checks

- Use the version-matched OpenAPI schema. Search consumers must work without albums or facets in the response. Measure pagination and ranking after filtering, including a first page containing only quiet items.
- Record cold import, unchanged rescan and changed-file rescan separately. Compare time and peak memory. Scanner improvements do not establish identity retention or inference speed.
- Test read-only external originals first. On a separate writable fixture set verify hierarchical tag round trips, sidecar conflicts and a move with its sidecar. Compare asset IDs, memberships and deliberate exceptions after rescan. Do not infer that XMP preserves every application decision.
- Leave remote backup, external notifications and cloud inference off. Use disposable local backup and recovery tests.

## Checks

| Area | Exercise | Record |
|---|---|---|
| Retrieval | Search exact phrases and visual descriptions | Expected matches among the first five results |
| Visibility | Quiet an item, a tag and a category, including mixed membership | Unexpected results on default views, covers, search and recommendations, plus deliberate retrieval |
| Identity | Rename and move disposable copies outside the application, then rescan | Lost memberships, duplicate entries and ambiguous matches |
| Portability | Round-trip approved keywords through XMP on writable test copies | Preserved keywords, unrelated fields and original hashes |
| Recovery | Interrupt indexing, restart and restore a disposable backup | Repeated work, missing items and lost decisions |
| Local operation | After provisioning, test with external network access denied | Features that stop working or attempt outbound connections |

For each check record pass, partial, fail or untested and distinguish UI behavior from API behavior. Share synthetic results only. Prefer configuration when it meets the goal. For each remaining gap, identify the smallest companion feature that would close it. A fork requires evidence that the gap cannot be handled through the API or an upstream contribution.
