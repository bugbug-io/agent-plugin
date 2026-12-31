# BugBug Step Actions

## Contents

- [YAML Selector Syntax](#yaml-selector-syntax)
- [Navigation](#navigation)
- [Mouse](#mouse)
- [Input](#input)
- [Assertions and Control Flow](#assertions-and-control-flow)
- [Script and Variables](#script-and-variables)
- [Scroll](#scroll)
- [Drag and Drop](#drag-and-drop)
- [Tabs and Context](#tabs-and-context)
- [Visual Regression](#visual-regression)
- [Accessibility](#accessibility)

Every step requires `action` and `action_details`.

Shared optional step fields:

- `name`: display name.
- `is_active`: boolean; omit unless intentionally disabling/enabling.
- `notes`: free-form notes.
- `execution`: `continue_on_failure`, `sleep`, `run_timeout`.
- `waiting_conditions`: entries with `condition`, `expected`, `is_active`. Valid condition names are in `semantic-validation.md`.
- `conditional_steps`: nested steps used by `ifCondition` and `repeat`; validated recursively.

Shared action-details fields available to many element actions:

- `selector`: target element selector; use the YAML syntax below.
- `drop_selector`: drag-and-drop drop target selector.
- `interaction_position`: `smart`, `custom`, `topLeft`, `topCenter`, `topRight`, `middleLeft`, `middleCenter`, `middleRight`, `bottomLeft`, `bottomCenter`, `bottomRight`.

## YAML Selector Syntax

XPath selectors must use an explicit prefix. Prefix selector strategies with:

- `xpath=` for XPath.
- `css=` for CSS.

Chain related selector groups with spaces around one of these operators:

- `>>` finds a descendant of the previous result.
- `<<` finds an ancestor of the previous result.
- `~` finds a sibling through the previous result's parent.

```yaml
selector: "xpath=//form[@id='login'] >> css=button[type='submit']"
```

Use one prefixed XPath when no relation is needed, for example
`xpath=//button[@type='submit']`.

YAML carries only the active selector of each selector group, for every step that
targets an element (`selector` and `drop_selector`). Alternative selectors a step
has in BugBug are not exported, and an import creates only the selectors written in
the file, so do not expect a round trip to keep them.

## Navigation

### `goto`

Required: `url`. Optional: `username`, `password`.

```yaml
- action: goto
  action_details:
    url: "https://example.com/login"
```

### `goBack`, `goForward`, `reloadPage`

No action-specific fields.

```yaml
- action: reloadPage
  action_details: {}
```

### `newTab`

Optional: `url`, `username`, `password`.

```yaml
- action: newTab
  action_details:
    url: "https://example.com/help"
```

## Mouse

Actions: `click`, `dblClick`, `rightClick`, `mouseDown`, `mouseUp`, `hover`.

Optional: `selector`, `interaction_position`, `modifier_keys`. Exported steps may contain coordinates through `client_x` and `client_y`.

```yaml
- action: click
  action_details:
    selector: "xpath=//button[@type='submit']"
    interaction_position: smart
```

## Input

### `type`

Required: `value`. Optional: `selector`, `has_secret_value`.

```yaml
- action: type
  action_details:
    selector: "xpath=//input[@name='password']"
    value: "{{password}}"
    has_secret_value: true
```

### `clear`

No action-specific fields. Usually use `selector`.

```yaml
- action: clear
  action_details:
    selector: "xpath=//input[@name='search']"
```

### `change`

Optional: `value`, `has_secret_value`, `selector`.

```yaml
- action: change
  action_details:
    selector: "xpath=//input[@name='email']"
    value: "{{email}}"
```

### `select`

Required: `select_type`, `value`. Optional: `selector`, `select_is_multiple`.

`select_type`: `text`, `value`, `index`.

```yaml
- action: select
  action_details:
    selector: "xpath=//select[@name='country']"
    select_type: value
    value: "PL"
```

### `uploadFile`

Required semantically: `file_source` or `project_artifact_id`. Optional: `selector`.

```yaml
- action: uploadFile
  action_details:
    selector: "xpath=//input[@type='file']"
    file_source: "artifacts/invoice.pdf"
```

### `mediaSource`

Required: `media_source_kind` (`audio` or `video`). Optional: `file_source` or `project_artifact_id`
(WAV, MP3, OGG, M4A or FLAC up to 60 s for audio, WebM/MP4 for video, max 10 MB); without a file the default fake device is used,
which also stops a clip that is playing. The step plays the file into a microphone or camera the page already has open, and
the next capture uses it too. A clip plays once, then the microphone is silent. Place the step after the app is ready to
listen, and use one step per utterance. The step fails if an open device reports that it cannot start playback; a device that does not answer in time only logs a warning.

```yaml
- action: mediaSource
  action_details:
    media_source_kind: audio
    file_source: "artifacts/voice.wav"
```

### `geolocation`

Required: `geolocation_mode` (`allow` or `deny`). For `allow`, `geolocation_latitude` and `geolocation_longitude`
go together; `geolocation_accuracy` (meters) is optional. For `deny`, coordinates are ignored.

```yaml
- action: geolocation
  action_details:
    geolocation_mode: allow
    geolocation_latitude: 52.2297
    geolocation_longitude: 21.0122
    geolocation_accuracy: 25
```

### `endTest`

Required: `end_test_status` (`passed`, `failed` or `skipped`). Ends the whole test with this status and skips the
remaining steps. `value` is an optional reason and supports `{{variables}}`.

```yaml
- action: endTest
  action_details:
    end_test_status: skipped
    value: "Order {{orderId}} is not available"
```

### `pasteFromClipboard`

No action-specific fields. Usually use `selector`.

```yaml
- action: pasteFromClipboard
  action_details:
    selector: "xpath=//textarea[@name='message']"
```

### `answerPrompt`

Required: `value`.

```yaml
- action: answerPrompt
  action_details:
    value: "yes"
```

## Assertions and Control Flow

### `assert`

Required: `assertion_property`, `assertion_type`. See `assertions.md` for all properties, types, companions, and examples.

```yaml
- action: assert
  action_details:
    selector: "xpath=//h1"
    assertion_property: textContent
    assertion_type: contain
    assertion_expected_value: "Dashboard"
```

### `ifCondition`

Required: assertion fields in `action_details` plus `conditional_steps` on the step.

```yaml
- action: ifCondition
  action_details:
    selector: "xpath=//*[contains(@class, 'notice')]"
    assertion_property: visible
    assertion_type: equal
    assertion_expected_value: true
  conditional_steps:
    - action: click
      action_details:
        selector: "xpath=//*[contains(@class, 'notice')]//button"
```

### `repeat`

Required: `conditional_steps` with the steps to repeat, plus one source in `action_details`. `repeat_source` (`times`, `file`, `elements` or `until`) sets the mode; exports always write it. Without it the mode follows from the keys you set:

- `assertion_property`: as many iterations as needed until the condition is met. The condition uses the same keys as `ifCondition` (`assertion_property`, `assertion_type`, `assertion_expected_value`, ..., plus `selector` for an element condition). It is checked before every iteration, including the first. If it is still not met after `repeat_max_iterations` iterations (1 to 1000, default 20), the step fails. `repeat_iteration_delay` (seconds, 0 to 300, default 1) is how long a check waits for the condition before the block runs again.
- `file_source`: one iteration per line of a txt file or per data row of a csv file. The import takes the file from the ZIP, otherwise from the target project's files: the file whose ID starts with the 8-character ID in `artifacts/<id>/<name>`, else the only file with that name. A file found in neither place leaves a file repeat without a file and an import warning.
- otherwise `selector`: one iteration per element matching the selector, counted once when the step runs. No match fails the step.
- otherwise `value`: a number of iterations, a whole number from 1 to 1000 or a `{{variable}}`. Quote it.

With `repeat_source`, only that mode's key is read. `repeat_source: elements` requires `selector`; `repeat_source: file` without `file_source` imports a file repeat without a file and warns. `project_artifact_id` is never exported and does not select the file mode. Use the repeat variables from `variables.md` inside the block. Blocks cannot be nested: no `ifCondition` or `repeat` inside a `repeat`, and no `repeat` inside an `ifCondition`. At most 1000 iterations.

```yaml
- action: repeat
  action_details:
    repeat_source: times
    value: "3"
  conditional_steps:
    - action: click
      action_details:
        selector: "css=button.load-more"
```

```yaml
- action: repeat
  action_details:
    repeat_source: file
    file_source: "artifacts/users.csv"
  conditional_steps:
    - action: type
      action_details:
        selector: "xpath=//input[@name='email']"
        value: "{{repeat.item.email}}"
```

```yaml
- action: repeat
  action_details:
    repeat_source: elements
    selector: "css=.product-card"
  conditional_steps:
    - action: assert
      action_details:
        assertion_property: pageShowsText
        assertion_type: equal
        assertion_expected_value: "{{repeat.item}}"
```

```yaml
- action: repeat
  action_details:
    repeat_source: until
    repeat_max_iterations: 10
    selector: "css=button.load-more"
    assertion_property: notVisible
    assertion_type: equal
    assertion_expected_value: true
  conditional_steps:
    - action: click
      action_details:
        selector: "css=button.load-more"
```

## Script and Variables

### `execute`

Required: `code`.

```yaml
- action: execute
  action_details:
    code: "window.localStorage.setItem('demo', 'true')"
```

### `setLocalVariable`

Required: `local_variable_name`, `local_variable_source`.

`local_variable_source`: `element`, `value`, `evaluate`.

Optional by source:

- `element`: use `selector`.
- `value`: use `value`.
- `evaluate`: use `code`, optional `is_target_document`.

```yaml
- action: setLocalVariable
  action_details:
    local_variable_name: "order_id"
    local_variable_source: element
    selector: "xpath=//*[@data-testid='order-id']"
```

## Scroll

### `scroll`

Required: `scroll_inside`, `scroll_to`.

Enums:

- `scroll_inside`: `window`, `element`.
- `scroll_to`: `coords`, `edge`, `untilNextStepElementIsVisible`, `elementIntoView`.
- `scroll_direction`: `down`, `up`, `right`, `left`.
- `scroll_edge`: `topLeft`, `topCenter`, `topRight`, `middleLeft`, `middleCenter`, `middleRight`, `bottomLeft`, `bottomCenter`, `bottomRight`.

Use `scroll_x`/`scroll_y` with `coords`, `scroll_edge` with `edge`, and `selector` when scrolling inside an element or into view.

```yaml
- action: scroll
  action_details:
    scroll_inside: window
    scroll_to: edge
    scroll_edge: bottomCenter
```

## Drag and Drop

### `dragAndDrop`

Optional but usually needed:

- `dnd_drag_on`: `coords` or `element`.
- `dnd_drag_x`, `dnd_drag_y`.
- `selector` for drag element.
- `dnd_drop_on`: `coords` or `element`.
- `dnd_drop_x`, `dnd_drop_y`.
- `drop_selector` for drop element.
- `dnd_drop_interaction_position`: same values as `interaction_position`.

```yaml
- action: dragAndDrop
  action_details:
    selector: "xpath=//*[@data-testid='card-1']"
    drop_selector: "xpath=//*[@data-testid='done-column']"
    dnd_drag_on: element
    dnd_drop_on: element
```

## Tabs and Context

### `closeTab`

No action-specific fields.

```yaml
- action: closeTab
  action_details: {}
```

### `switchContext`

Optional: `tab_no`, `window_no`, `frame_no`, `frame_src`, `value`.

`value`: `topFrame`, `iframe`.

```yaml
- action: switchContext
  action_details:
    value: iframe
    frame_src: "checkout"
```

## Visual Regression

### `elementVisualRegression`, `pageVisualRegression`

Optional:

- `visual_regression_max_diff`: number.
- `visual_regression_ref_screenshots`: list of screenshots. Each entry may include `file_source`, `project_artifact_id`, `browser_name`, `os_name`, `screen_size_type`, `profile`, `method`, `capture_at`.
- `selector` is normally required for `elementVisualRegression`.

```yaml
- action: elementVisualRegression
  action_details:
    selector: "xpath=//*[contains(@class, 'hero')]"
    visual_regression_max_diff: 0.05
    visual_regression_ref_screenshots:
      - file_source: "artifacts/hero-baseline.png"
        browser_name: "Chrome"
        screen_size_type: "desktop"
```

## Accessibility

### `accessibilityCheck`

Optional (omit or use `null` to inherit project defaults):

- `accessibility_standard`: `wcag2a`, `wcag2aa`, `wcag21aa` or `wcag22aa`.
- `accessibility_detect_issues_type`: `critical`, `serious`, `moderate` or `minor`.
- `accessibility_include_best_practices`: boolean.
- `accessibility_scope`: `page` (default) or `element`. With `element`, set `selector` to the element to scan.
- `accessibility_disabled_rules`: list of axe-core rule IDs to skip. Omit to use the project default; an empty list skips nothing.
- `selector` is used only when `accessibility_scope` is `element`; otherwise the step scans the whole page.

```yaml
- action: accessibilityCheck
  action_details:
    accessibility_standard: wcag22aa
    accessibility_detect_issues_type: serious
    accessibility_scope: element
    selector: "css=main"
```
