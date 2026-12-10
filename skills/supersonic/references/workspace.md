# Manage the workspace without taking a task

Use the schemas advertised by `tools/list`. Some deployments may not yet expose every operation below. If a requested operation is missing, report that limitation rather than borrowing another credential.

**Tasks.** Inspect the board's roles and statuses. Use `create` for work in a waiting or claimable stage, `edit` to update an unleased task, and `reorder` to place it before a peer in its role queue. Use `depend` only for a real prerequisite: a link to a brief is not a blocker. Respect active leases. Use `archive` only when the user intends removal from the board.

**Documents.** Find active pages with `list_pages`. Use `create_page`, `rename_page` and `move_page` to organize them. For renames and moves, use the title or location you actually read as the base. To edit Markdown:

1. Read the intended range with `read_passage` (1-based, inclusive lines).
2. Call `patch_passage` with its document ID, range, observed `base_revision` and replacement.
3. On conflict, reread and reconsider the passage; never replay stale offsets against a newer revision. Report the committed revision. Use `link_evidence` to attach the page to a task when requested.

**Events.** A meeting is a standalone event; a task deadline is not. Confirm the intended time zone and duration if unclear. Call `create_event` with a title, ISO 8601 start and end timestamps with offsets, and optional agenda document ID and related task IDs. Read `list_events` before changing an event: `update_event` replaces details **and links**, so retain existing values unless asked to change them. Use `delete_event` only for an explicitly requested cancellation.

**Example:** To prepare a review, find the intended task, create an agenda page, write its opening passage, then schedule the review with that page's ID and the task ID. Report their stable references. If scheduling fails after the page is saved, report the partial result and reuse the page; don't create a duplicate.
