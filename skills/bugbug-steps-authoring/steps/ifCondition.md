# ifCondition

## Description

Branch execution based on an assertion condition.

Common payload fields are documented in [Common step fields](_common-fields.md).

## Required Fields

| Field | Type | Description |
| --- | --- | --- |
| `assertionExpectedValue` | `string \| null` | Expected assertion value when applicable. Boolean properties (exist, notExist, visible, notVisible, checked, notChecked, disabled, notDisabled, hasNotAttribute, hasClass, hasNotClass, mediaLoaded) require the string "true" or "false". |
| `assertionJavaScript` | `string \| null` | Custom JavaScript used by script-based conditions. |
| `assertionProperty` | `"checked" \| "count" \| "customJavaScript" \| "exist" \| "notChecked" \| "notExist" \| "notVisible" \| "textContent" \| "hasAttribute" \| "hasNotAttribute" \| "value" \| "visible" \| "pageTitle" \| "pageShowsText" \| "pageDoesNotShowText" \| "pageUrlIs" \| "downloadStarted" \| "variableValue" \| "clipboardValue" \| "disabled" \| "notDisabled" \| "hasStyle" \| "hasClass" \| "hasNotClass" \| "seoTag" \| "urlQueryParam" \| "mediaLoaded" \| "requestResponse"` | Assertion property to inspect for the branch condition. |
| `assertionType` | `"contain" \| "equal" \| "greaterThan" \| "lessThan" \| "match" \| "notContain" \| "notEqual" \| "notMatch" \| "any"` | Assertion operator used to evaluate the branch condition. |
| `assertionVariableName` | `string \| null` | Variable name used by variable-based conditions. |

## Optional Fields

| Field | Type | Description |
| --- | --- | --- |
| `assertionAttributeName` | `string \| null` | Target name of attribute, style, class, meta tag, query parameter and request response assertions. |
| `assertionCaseInsensitive` | `boolean \| null` | Ignore letter case in text comparisons. Null uses legacy behavior; omitted updates keep the current setting. |
| `selectorsPresets` | `array<object>` | Target selectors used to locate the element for the condition. |
