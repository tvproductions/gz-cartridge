# GZ Lite migration and 0.1 design handoff

Observed December 1, 2026 on `main`, at `e4c2d3d8f82005b41786d11aeb7787f5db55d108` before the migration save point.

## Resume the 0.1 design review

Start with [PR #5](https://github.com/tvproductions/gz-cartridge/pull/5) and the [design map](../design/map.md). The PR was open at `15db8e37f5ca6aab13c325d0dec32e40dfa99edd` and contains the draft 0.1 records design and the T4–T6 research. Confirm the current PR head and review state, then use the research to prepare the owner’s review of T1–T3. The next decision record should identify the exact proposal, the owner’s decision, and any remaining open items. T7 depends on the gzcontractor design.

The [project rules](../../AGENTS.md) and [design map](../design/map.md) govern the approval sequence. The owner settles HITL items and approves the design spec before normative prose goes into `spec/`. Validator code requires owner review of the 0.1 spec draft. [ADR-0001](../adr/ADR-0001-001-separate-spec-repository.md) remains the project’s record for the separate spec repository.

## Migration and verification

- The owner authorized applying the migration from gz-starter 0.12.1 (`a1c3550eac441b0a7beaddc66fb00c58ce0f1e6a`) to GZ Lite 0.15.0 (`417808a4f89d9b89f8610160b7a50780187bb126`). The [active lock](../../.gzlite/bundle.lock.json) records the new release and the [saved legacy lock](../../.gzlite/migrated/.gz-starter/bundle.lock.json) matches the previous lock byte for byte. The original commit above is the rollback reference. [GZ Lite 0.15.0 release](https://github.com/tvproductions/gzlite/releases/tag/v0.15.0)
- The pinned `gzlite status` reported `configured`, and `gzlite freshen` reported `current` with an empty write plan. The ADR policy file’s SHA-256 matches the lock. The earlier isolated release checkout passed 52 migration tests using uv 0.13.10 and managed CPython 3.14.10.
- Codex listed Superpowers 7.0.2 and gz-skills 0.15.1 as enabled for this project. The heavy profile is retained, and Backplane 0.4.0 remains disabled pending readiness and explicit adoption. A fresh Codex process found the project’s `gzl-update` skill and the outside-project control did not. Discovery of individual skills from the two enabled plugins remains unverified.
- Product tests are inapplicable at this checkpoint. The repository is pre-implementation and has no executable application, test suite, Python project manifest, or adopter verifier hook. GitHub lists only the Copilot PR reviewer workflow. The product has no published release. The design target is 0.1, with its scope and approval still in design review.
