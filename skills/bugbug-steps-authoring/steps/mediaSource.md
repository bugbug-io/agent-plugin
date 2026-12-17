# mediaSource

## Description

Replace the browser microphone or camera input with a file from the project Files library. Without a file the default fake device is used. If the page already holds an open microphone or camera, the file is played into it immediately. The step fails when the device reports that playback cannot start; a device that does not answer in time only logs a warning; otherwise the file is used by the next capture. A clip plays once and then the microphone is silent. Works only when the test or project media permission is `always_accept` or `custom_source`; otherwise the run fails with `MEDIA_SOURCE_PERMISSIONS_NOT_ACCEPTED`.

Common payload fields are documented in [Common step fields](_common-fields.md).

## Required Fields

| Field | Type | Description |
| --- | --- | --- |
| `mediaSourceKind` | `"audio" \| "video"` | Device to replace: `audio` (microphone, WAV, MP3, OGG, M4A or FLAC up to 60 s) or `video` (camera, WebM or MP4). |

## Optional Fields

| Field | Type | Description |
| --- | --- | --- |
| `projectArtifactId` | `string \| null` | ID of a file from the project Files library (max 10 MB). Omit to return to the default fake device, which stops a clip that is playing. |
| `selectorsPresets` | `array<object>` | Element selector presets required by element-targeting steps variants. |
