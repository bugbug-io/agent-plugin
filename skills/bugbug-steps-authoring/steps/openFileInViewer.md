# openFileInViewer

## Description

Open a file in a new hosted viewer tab for assertions: the file linked by the targeted element, or the latest file downloaded during the test run. Requires the file viewer feature.

Common payload fields are documented in [Common step fields](_common-fields.md).

## Required Fields

No step-specific required fields.

## Optional Fields

| Field | Type | Description |
| --- | --- | --- |
| `fileViewerSource` | `"element" \| "download"` | Open the file linked by the element targeted by selectorsPresets (element, default) or the latest file downloaded during the test run (download). Put the step that starts the download before a download step. |
| `selectorsPresets` | `array<object>` | Target selectors used to locate the file download link. Required when fileViewerSource is element. |
