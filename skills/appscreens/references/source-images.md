# Saved source image round trip

Use this workflow when the user wants to retrieve existing source images, update selected files locally, and replace their exact assignments. It also supports automated screenshot regeneration for an existing project. Use the ordinary local import workflow for a first import without an AppScreens manifest.

## Download the saved assignments

Check the live capabilities and tool schemas for `get_project_source_images`, `get_asset_download` and `plan_project_source_image_import`. Reads need project and asset access; saving replacements also needs the existing upload and project-write tools. Missing tools or scopes stop the affected phase without a direct Firebase bypass.

Call `get_project_source_images` with the selected project, requested filters and `limit: 20`. Each part has a `manifest`, `downloads`, and `unavailable`. It covers explicit assignments, including those using a public source saved in a copied project. Inherited language and device fallbacks stay intact.

1. Save each part in a separate folder with its own `appscreens.json`. Download the files to their returned relative paths and verify sizes and SHA-256 before requesting the next part. Account-owned links expire within five minutes.
2. Add `count` to your progress toward `total`. This counts both downloaded and unavailable assignments. A slot with unknown size is unavailable. Keep its assignment and continue even if a whole part has zero downloads.
3. Repeat the same filters with the returned `nextCursor` as `cursor` until `nextCursor` is null. On `PROJECT_READ_CURSOR_MISMATCH`, restart the selection without a cursor in a new folder. Finish collecting the parts before editing. If every part lacks downloads, report the unavailable reasons and ask for the missing originals or a different selection.

If the read returns `PROJECT_SOURCE_IDS_NOT_PERSISTED`, report the affected pages and use its returned recovery arguments with authorized project edits. `project.repairIds` is an explicit write that persists page and layer IDs, keeps the artwork, copy and source assignments, and preserves the prior design in project history. It is never an automatic write during a source read. If the customer wants to inspect that baseline first, use `get_project_version` within the plan's history window. Send `operations: [{"op":"project.repairIds"}]` to `apply_project_changes` with the current `baseRevision`, `revisionHash`, an idempotency key, and any required edit session. The new revision can retain the same design hash because only the IDs became persistent. On a read-only connection, explain that someone with project write access must repair the reported IDs. After the save, refresh the page IDs and request the intended sources again.

If a read or repair returns `PROJECT_LEGACY_LAYOUT_REQUIRES_EDITOR_SAVE`, open and save the project in the AppScreens editor so it can migrate the original layout. Reload the saved revision and request the same sources.

Use the host's file tools to keep each download inside its part folder, reject symlinks and preserve the filenames. Keep URLs and credentials out of manifests and send no AppScreens credentials to Storage.

Account-owned downloads use generation-pinned signed URLs. Inherited public sources have `expiresAt: null`; their URLs do not pin the observed generation. Repeat the affected part's original request for an expired link or checksum mismatch and verify the refreshed files. `get_asset_download` serves account-owned assets only. Use the links returned by the project tool for inherited sources and keep unused fallback assignments unless the customer asks to remove them. Private inherited sources remain unavailable; never request another account's tokens or bypass ownership checks.

The browser's Upload Screenshots and Upload Images dialogs offer the same saved-source ZIP workflow. These files are the stored source bytes, which the browser may have resized or encoded during the original upload. They are not the final designed/exported screenshot pages. Stable screenshot and element IDs in the manifest distinguish several frames on one page and survive reordering. A duplicate project has fresh IDs and needs its own manifest.

## Plan before uploading

After the user edits or regenerates selected files, compute each one's byte count and SHA-256 with your own tools, for example `wc -c` and `shasum -a 256`. Plan each changed part separately with `plan_project_source_image_import`, using that part's original manifest and local `{path, sha256, sizeBytes}` records. In the browser, import one part folder at a time. Omit missing files; never substitute an empty file or a null assignment. This planner uses the same change rules as the browser importer. Apply the reviewed changes for each part against the current revision.

Review the plan's rows and summary:

- `unchanged`: leave the current assignment untouched and skip upload. This includes an unedited baseline file even if someone subsequently changed the destination.
- `changed`: the edited file can replace the exact existing destination after review.
- `missing`: leave the existing assignment untouched. Missing files never mean deletion.
- `conflict`: show the reason and reconcile the destination before applying. Do not overwrite a removed slot, another project, a changed source language or a newer remote assignment by guessing an ID or updating only a revision.

Use a bounded selection if the live response reports size or count limits. The manifest is a mapping aid, not proof of account ownership or permission. Planning does not save or reserve the project revision.

## Upload and save the selected changes

Upload only reviewed changed files with the `create_asset_upload`, form upload and `complete_asset_upload` steps in [asset import](asset-import.md#local-screenshots). Check each file's SHA-256 against the plan just before uploading, so a file changed after review is not uploaded. Keep the completed asset IDs. An existing asset is never overwritten in Storage; a replacement is a new asset assigned to the existing slot. Identical selected bytes may reuse one completed owned asset within the same import and compatible asset kind.

For device-frame sources use `assign_device_screenshots`; for image elements use `assign_project_images`. Map each selected row's element, language and target to its newly completed asset ID, with `sourceField: row.entry.field` to preserve base, explicit translation or legacy-image provenance. Re-plan after any concurrent write or language change. Apply the reviewed assignments once with the current revision; if the two asset kinds need separate calls, use the revision returned by the first. Disabled stored locales are preserved by export; enable a locale deliberately through the existing settings workflow before attempting a write that requires it.

Read back the resulting project and keep its new revision and asset IDs. Do not delete prior assets or restore the whole project to recover a partial import. A repeated import of the same selected bytes should produce no replacements, including browser input files that were transformed during upload. The shared planner uses stored/input fingerprints for this decision.

For new device screenshot assignments, use the display device IDs returned by `plan_device_screenshot_import`. The output size and the device shown inside it can have different IDs. Assign captures in the source language or an enabled project language.

Render and visually inspect the changed combinations when included in the task. Final export and store delivery use their existing review workflows; importing source images does not itself render, publish, or change store metadata.
