# assert

## Description

Create an assertion step.

Common payload fields are documented in [Common step fields](_common-fields.md).

## Required Fields

| Field | Type | Description |
| --- | --- | --- |
| `assertionExpectedValue` | `string \| null` | Expected assertion value when applicable. Boolean properties (exist, notExist, visible, notVisible, checked, notChecked, disabled, notDisabled, hasNotAttribute, hasClass, hasNotClass, mediaLoaded) require the string "true" or "false". |
| `assertionJavaScript` | `string \| null` | Custom JavaScript used by script-based assertions. |
| `assertionProperty` | `"checked" \| "count" \| "customJavaScript" \| "exist" \| "notChecked" \| "notExist" \| "notVisible" \| "textContent" \| "hasAttribute" \| "hasNotAttribute" \| "value" \| "visible" \| "pageTitle" \| "pageShowsText" \| "pageDoesNotShowText" \| "pageUrlIs" \| "downloadStarted" \| "variableValue" \| "clipboardValue" \| "disabled" \| "notDisabled" \| "hasStyle" \| "hasClass" \| "hasNotClass" \| "seoTag" \| "urlQueryParam" \| "mediaLoaded" \| "requestResponse"` | Assertion property to inspect, for example text or value. |
| `assertionType` | `"contain" \| "equal" \| "greaterThan" \| "lessThan" \| "match" \| "notContain" \| "notEqual" \| "notMatch" \| "any"` | Assertion operator used by BugBug. |
| `assertionVariableName` | `string \| null` | Variable name used by variable-based assertions. |
| `selectorsPresets` | `array<object>` | Target selectors used by the element-related assertion. |

## Optional Fields

| Field | Type | Description |
| --- | --- | --- |
| `assertionAttributeName` | `string \| null` | Target name of attribute, style, class, meta tag, query parameter and request response assertions. |
| `assertionCaseInsensitive` | `boolean \| null` | Ignore letter case in text comparisons. Null uses legacy behavior; omitted updates keep the current setting. |
