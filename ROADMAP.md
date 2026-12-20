# Roadmap

Updated December 20, 2026 · Design and evaluation · No installable release yet

**First goal** — Find a saved image quickly and decide when it can resurface. Start with the smallest addition to Immich that delivers that experience. Milestones describe acceptance criteria, not release dates.

## Foundations

- [x] Publish the project scope, AGPL-3.0-only license and contribution guidelines.
- [x] Define a reproducible [Immich 4.0 compatibility study](EVALUATION.md).
- [ ] Run the study and publish synthetic results. The protocol alone is not evidence of compatibility.

## Now · Can stock Immich do it?

Use a disposable Immich v4.0.0 installation and 30 synthetic assets. Record the exact version and repeat relevant failures against a newer patch before treating them as product gaps.

| Question | Evidence to collect |
|---|---|
| Can built-in tags express the rules? | Test bulk edits, child tags and an item with two unrelated tags. Check results before and after a restart. |
| Can Quiet prevent surprises? | Count unintended appearances on the timeline, in search, covers, memories and related items. Confirm deliberate retrieval. Report each client separately. |
| Does identity survive a move? | Compare IDs, tags, sidecars and album membership after a rename, a copy and a rescan. Flag ambiguous matches. |
| Can we rely on local search? | Record exact text and visual matches, pagination after filtering, offline behavior and peak memory. |
| Is recovery usable? | Restore a disposable catalog and verify decisions and original hashes. |

**Decision point** — Publish a UI and API comparison with pass, partial, fail or untested for each check. Prefer configuration if it works. If the API is sufficient, prototype a companion view for the unmet need. Document any upstream limitation before considering a fork.

## v0.1 · Everyday browsing

Deliver one workflow from opening a library to finding an item, adjusting its visibility and finding it again deliberately.

- [ ] Browse and search with originals mounted read-only. Keep confirmed tags and decisions across restarts.
- [ ] Apply Quiet to an item, tag or category. Support an explicit exception and undo. Keep quiet items out of every default surface the companion controls.
- [ ] Show exactly which other clients can still display an item. Quiet is a browsing preference, not a security control.
- [ ] Verify offline use, no external uploads or inference fallback, local backup, restore and rollback. Include setup and uninstall instructions.

**Release test** — No unexpected appearances in supported views, every quiet fixture deliberately retrievable, all original hashes unchanged and all decisions restored. Publish known limitations alongside the candidate.

## v0.2 · Faster curation

Reuse upstream OCR and visual retrieval first. Benchmark suggestions against reviewed synthetic examples. Compare correction time, missed matches and resource use. Preserve a controlled vocabulary and keep suggestions separate from confirmed tags. Explore opt-in face grouping for photographs only.

## v0.3 · Portable organization

Preview file placements without moving anything. Verify identical copies, collisions, sidecar conflicts and undo on disposable files. Require a successful restore rehearsal before offering an opt-in move operation.

## Later decisions

Choose desktop packaging after evaluating the browser workflow. Consider richer automation only after the everyday workflow is reliable. Contributions are welcome through the [contribution guide](CONTRIBUTING.md). Use synthetic examples only.
