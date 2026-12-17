# Voice assistants and other microphone or camera flows

Voice assistants, dictation, voice search, camera previews, and video calls read
a microphone or camera nobody can speak into or point at. BugBug replaces the
device with a file from the project Files library, so the test controls exactly
what the app hears or sees.

## Choose where the file is set

| Need | Use |
| --- | --- |
| Every capture of every test hears or sees the same file | Project media permission `custom_source` with a project file |
| Every capture of one test hears or sees the same file | Test-level `browser.media_devices_permission: custom_source` with `media_source_audio` or `media_source_video` |
| A specific moment of the test, or several different utterances | A `mediaSource` step (`bugbug-steps-authoring`) |

Both settings and the step need the effective media permission to be
`always_accept` or `custom_source`. Otherwise the step fails with
`MEDIA_SOURCE_PERMISSIONS_NOT_ACCEPTED`. Each setting is optional: a device
without a file stays the default fake device.

## Why voice assistants need a step, not a setting

A file set on the project or test starts playing the moment the app opens the
microphone. Voice assistants open it first and only then switch to a listening
state, so a setting-level clip can finish before the app listens. A
`mediaSource` step plays the clip into the microphone the app already holds
open, at the point you choose.

- Leave the project and test microphone files empty for these flows.
- A clip plays once, then the microphone is silent. Add one `mediaSource` step
  for each utterance.
- A `mediaSource` step without a file returns the microphone to the default fake
  device and stops a clip that is playing.
- The step fails when an open device reports that it cannot start playback. A
  device that does not answer in time only logs a warning and the step passes,
  so always assert the transcript.
- The camera works the same way and keeps the last frame when the file ends. Its
  sound is not used.

## Flow pattern

1. `goto` the app and sign in with the usual auth component.
2. Click the control that starts the voice session or microphone.
3. Wait for the listening state: an `assert` on the status text or element that
   the app shows when it listens (for example "Agent Listening"). Do not
   continue on a fixed `sleep`.
4. Add a `mediaSource` step with `mediaSourceKind: audio` and the utterance file.
5. `assert` the transcript the app shows for what it heard.
6. `assert` the app's reply, then wait for the listening state again before the
   next utterance.

```yaml
- action: click
  action_details:
    selector: xpath=//*[@data-testid="start-voice"]
- action: assert
  action_details:
    assertion_property: textContent
    assertion_type: equal
    assertion_expected_value: 'Agent Listening'
    selector: xpath=//*[@data-testid="voice-status"]
- action: mediaSource
  action_details:
    media_source_kind: audio
    file_source: artifacts/what-is-regression-testing.wav
- action: assert
  action_details:
    assertion_property: textContent
    assertion_type: contains
    assertion_expected_value: 'regression testing'
    selector: xpath=//*[@data-testid="transcript"]
```

Adapt selectors, status text, and file names to the tested app
(`bugbug-selectors-authoring` for selectors).

## Files

- Use short, clear WAV, MP3, OGG, M4A or FLAC clips, up to 60 seconds and 10 MB.
  Camera files are WebM or MP4, up to 10 MB.
- List the project Files library first (`bugbug.files.list` in
  `bugbug_run_code_in_sandbox`) and reuse a file before uploading another
  (`bugbug_files_upload`).

## Recording the flow

In the recorder, open **Media input**, choose Microphone or Camera, pick a file,
and click **Play and record step** once the app shows its listening state.
BugBug plays the clip and adds the `mediaSource` step at that point. Tell the
user to do this instead of recording the speech live.

## Debugging
- The transcript stays empty and the step passed: the app was not listening
  yet. Add the listening-state assertion before the step.
- The step fails: the file is unplayable or the device reported a playback error.
  Check the file format and length.
- Nothing changes on the page: the permission is `disabled` or `always_decline`,
  or the app captures audio outside the tested page's `getUserMedia`. Check the
  permission first.
