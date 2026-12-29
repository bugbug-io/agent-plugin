# Assertions

## Contents

- [Fields](#fields)
- [Assertion Properties](#assertion-properties)
- [Assertion Types](#assertion-types)
- [Case Sensitivity](#case-sensitivity)
- [Examples](#examples)

Use this file for `action: assert` and `action: ifCondition` assertion details.

## Fields

Required for all assertions:

- `assertion_property`
- `assertion_type`

Common optional companions:

- `assertion_case_insensitive`: optional boolean or null; see Case Sensitivity below.
- `assertion_expected_value`: string, number, boolean, or null.
- `assertion_java_script`: required when `assertion_property: customJavaScript`.
- `assertion_variable_name`: required when `assertion_property: variableValue`.
- `selector`: required for element-scoped checks unless the exported step intentionally uses coordinates or browser state.
- `interaction_position`: `smart`, `custom`, `topLeft`, `topCenter`, `topRight`, `middleLeft`, `middleCenter`, `middleRight`, `bottomLeft`, `bottomCenter`, `bottomRight`.

Test import rejects assertions that cannot work: a missing `selector`, script or variable name, an operator the property does not support, or a non-numeric `count`. The error names the group and step to fix.

## Assertion Properties

| Property | Scope | Notes |
| --- | --- | --- |
| `checked` | element | Checkbox/radio is checked. |
| `count` | element | Number of matched elements; use numeric expected value. |
| `customJavaScript` | page | Requires `assertion_java_script`; expected value is compared to script result. |
| `exist` | element | Element exists. |
| `notChecked` | element | Checkbox/radio is not checked. |
| `notExist` | element | Element does not exist. |
| `notVisible` | element | Element exists but is not visible. |
| `textContent` | element | Element text. |
| `value` | element | Input/control value. |
| `visible` | element | Element is visible. |
| `pageTitle` | page | Browser page title. |
| `pageShowsText` | page | Page contains visible text. |
| `pageDoesNotShowText` | page | Page does not contain visible text. |
| `pageUrlIs` | page | Current page URL. |
| `downloadStarted` | page | Download event/name. |
| `variableValue` | page | Requires `assertion_variable_name`. |
| `clipboardValue` | page | Browser clipboard value. |
| `disabled` | element | Element is disabled. |
| `notDisabled` | element | Element is enabled. |
| `hasStyle` | element | Computed CSS property; requires `assertion_attribute_name` (property). |
| `hasClass` / `hasNotClass` | element | Element has / lacks a class; requires `assertion_attribute_name` (class), `equal` with `true`. |
| `mediaLoaded` | element | Image, video or audio finished loading; `equal` with `true`. |
| `seoTag` | page | `title`, `description`, `robots`, `canonical`, `h1`, `lang`, `og:*`, `twitter:*`; requires `assertion_attribute_name`. `any` = tag exists. |
| `urlQueryParam` | page | Query parameter of the current URL; requires `assertion_attribute_name`. `any` = parameter exists. |
| `requestResponse` | page | HTTP status of the latest request matching the URL pattern in `assertion_attribute_name` (`*` wildcard); operators `equal`, `notEqual`, `greaterThan`, `lessThan`. |

## Assertion Types

Schema-supported values: `contain`, `equal`, `greaterThan`, `lessThan`, `match`, `notContain`, `notEqual`, `notMatch`, `any`.

Sensible combinations:

- Boolean element state (`checked`, `exist`, `visible`, `disabled`, and negated variants): use `equal` with `true`.
- Text/value/page URL/title/clipboard/variable: use `contain`, `equal`, `match`, `notContain`, `notEqual`, `notMatch`.
- Counts and numeric values: use `equal`, `greaterThan`, `lessThan`.
- `downloadStarted`: use `any` when only the event matters, or text match types when checking a file name.
- `customJavaScript`: use `equal` with the expected script result.

## Case Sensitivity

Set `assertion_case_insensitive` in `action_details` for `assert` and `ifCondition`: `true` ignores case, `false` respects it. Supported only for text comparisons: text/value, page URL/title/text, clipboard/variable, attribute values, CSS style values, meta tag values, URL query parameters, and filenames.

Omission or `null` restores legacy behavior: ordinary `contain`/`notContain` ignores case; equality, regex, and whole-page text respect it. Include only overrides of these defaults; export omits redundant flags.

## Examples

Element text:

```yaml
- action: assert
  action_details:
    selector: "xpath=//h1"
    assertion_property: textContent
    assertion_type: contain
    assertion_expected_value: "Dashboard"
```

Page URL:

```yaml
- action: assert
  action_details:
    assertion_property: pageUrlIs
    assertion_type: contain
    assertion_expected_value: "/dashboard"
```

Count:

```yaml
- action: assert
  action_details:
    selector: "xpath=//*[contains(@class, 'todo-item')]"
    assertion_property: count
    assertion_type: greaterThan
    assertion_expected_value: 0
```

Custom JavaScript:

```yaml
- action: assert
  action_details:
    selector: "xpath=//body"
    assertion_property: customJavaScript
    assertion_type: equal
    assertion_java_script: "return document.readyState === 'complete'"
```

Variable value:

```yaml
- action: assert
  action_details:
    assertion_property: variableValue
    assertion_variable_name: "order_id"
    assertion_type: match
    assertion_expected_value: "^[A-Z0-9-]+$"
```
