# Semantic Validation

Schema validation checks structure. Semantic validation checks whether the selected `action` matches the provided `action_details`, using the rules below.

## Required Action Details

| Action | Required fields | Recommended fields |
| --- | --- | --- |
| `goto` | `url` | |
| `newTab` | | `url` |
| `type` | `value` | `selector`, `has_secret_value` for secrets |
| `change` | | `selector`, `value` |
| `click`, `dblClick`, `rightClick`, `mouseDown`, `mouseUp`, `hover`, `clear` | | `selector` unless intentionally coordinate/browser-state based |
| `assert` | `assertion_property`, `assertion_type` | assertion companion fields from `assertions.md` |
| `execute` | `code` | |
| `select` | `select_type`, `value` | `selector`, `select_is_multiple` |
| `scroll` | `scroll_inside`, `scroll_to` | `scroll_x`/`scroll_y`, `scroll_edge`, or `scroll_direction` as required by mode |
| `setLocalVariable` | `local_variable_name`, `local_variable_source` | `selector`, `value`, or `code` depending on source |
| `answerPrompt` | `value` | |
| `uploadFile` | `file_source` or `project_artifact_id` | `selector` |
| `mediaSource` | `media_source_kind` | `file_source` or `project_artifact_id` |
| `geolocation` | `geolocation_mode` | `geolocation_latitude` + `geolocation_longitude` (both or neither), `geolocation_accuracy` |
| `endTest` | `end_test_status` (`passed`, `failed` or `skipped`) | `value` (reason, supports `{{variables}}`) |
| `ifCondition` | `assertion_property`, `assertion_type`, `conditional_steps` | assertion companion fields from `assertions.md` |
| `repeat` | `conditional_steps` plus one source: `value`, `file_source`, `selector`, or a condition (`assertion_property` + `assertion_type`) | `repeat_source` (`times`, `file`, `elements`, `until`); `value` is a whole number 1–1000 or `{{variable}}`; `elements` requires `selector`; `until` requires the condition, `repeat_max_iterations` is 1–1000 (default 20), `repeat_iteration_delay` is 0–300 seconds (default 1) |
| `dragAndDrop` | | `dnd_drag_on`, drag coords/selector, `dnd_drop_on`, drop coords/selector |
| `elementVisualRegression`, `pageVisualRegression` | | `visual_regression_ref_screenshots` with `file_source` or `project_artifact_id` when references are supplied |
| `accessibilityCheck` | `selector` when `accessibility_scope: element` | `accessibility_*` fields from `step-actions.md`; omit them to use project defaults |

Actions not listed above use empty action details or shared selector fields only: `goBack`, `goForward`, `reloadPage`, `pasteFromClipboard`, `closeTab`, `switchContext`.

## Assertion Companions

- `assertion_property: customJavaScript` requires `assertion_java_script`.
- `assertion_property: variableValue` requires `assertion_variable_name`.
- Most assertions need `assertion_expected_value` unless `assertion_type: any` is intentional.

## Waiting Conditions

Schema allows any string, but valid condition names are:

- `documentComplete`
- `elementIsVisible`
- `elementIsNotCovered`
- `elementIsNotAnimating`
- `elementIsNotDisabled`
- `elementHasFocus`
- `elementHasAttribute`
- `networkIdle` (default expected value is `"2"`)
- `pageNavigationAfterExecution`

## Recursion

Nested `conditional_steps` are validated recursively. Rules are conservative: selector omissions and secret-like literals are warnings, while missing action-required fields are errors.

- A `repeat` whose `conditional_steps` contain an `ifCondition` or `repeat`, or a `repeat` inside an `ifCondition`, is an error: blocks cannot be nested.
- `{{repeat.index}}`, `{{repeat.number}}`, `{{repeat.total}}` or `{{repeat.item}}` outside a `repeat` block is a warning: they resolve only inside the block.
- A variable named `repeat` is hidden inside a `repeat` block, where `repeat` means the loop variables, and the app and API no longer accept it for a new or renamed variable (`reservedVariableName`). Warn and suggest another name.
- A variable `key` or `local_variable_name` should contain only ASCII letters, digits, `_` and `-`, up to 50 characters, and not be a built-in variable name. The app and API reject other new or renamed names (`invalidVariableName`, `maxLength`, `systemVariableOverrideNotAllowed`); import accepts them with an `invalid_variable_name` warning, so warn when a new name breaks these rules.
