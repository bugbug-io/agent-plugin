# repeat

## Description

Run the steps of its block once per iteration: a number of times, once per line or csv row of a project file, once per element matching selectorsPresets (max 1000 iterations), or until a condition is met (max repeatMaxIterations iterations). Create this step first, then create the steps of its block in a later call with blockId = the id it returned (atIndex null adds each one at the end of the block). Inside the block use {{repeat.index}} (0-based), {{repeat.number}} (1-based), {{repeat.total}} (empty for until) and {{repeat.item}} (csv column: {{repeat.item.column}}; equals the index for times; not available for until). Blocks cannot be nested: no ifCondition or repeat inside a repeat, and no repeat inside an ifCondition. Requires the repeat feature.

Common payload fields are documented in [Common step fields](_common-fields.md).

## Required Fields

No step-specific required fields.

## Optional Fields

| Field | Type | Description |
| --- | --- | --- |
| `assertionAttributeName` | `string \| null` | until only: target name of attribute, style, class, meta tag, query parameter and request response conditions. |
| `assertionCaseInsensitive` | `boolean \| null` | until only: ignore letter case in text comparisons of the exit condition. |
| `assertionExpectedValue` | `string \| null` | until only: expected value of the exit condition when applicable. |
| `assertionJavaScript` | `string \| null` | until only: custom JavaScript of a script-based exit condition. |
| `assertionProperty` | `"checked" \| "count" \| "customJavaScript" \| "exist" \| "notChecked" \| "notExist" \| "notVisible" \| "textContent" \| "hasAttribute" \| "hasNotAttribute" \| "value" \| "visible" \| "pageTitle" \| "pageShowsText" \| "pageDoesNotShowText" \| "pageUrlIs" \| "downloadStarted" \| "variableValue" \| "clipboardValue" \| "disabled" \| "notDisabled" \| "hasStyle" \| "hasClass" \| "hasNotClass" \| "seoTag" \| "urlQueryParam" \| "mediaLoaded" \| "requestResponse" \| null` | until only, required: assertion property to inspect for the exit condition. |
| `assertionType` | `"contain" \| "equal" \| "greaterThan" \| "lessThan" \| "match" \| "notContain" \| "notEqual" \| "notMatch" \| "any" \| null` | until only, required: assertion operator used to evaluate the exit condition. |
| `assertionVariableName` | `string \| null` | until only: variable name used by a variable-based exit condition. |
| `projectArtifactId` | `string \| null` | file only: id of a .txt or .csv file from the project Files library. |
| `repeatIterationDelay` | `number \| null` | until only: how many seconds to wait for the condition to be met before running the block again. Null or omitted means 1. |
| `repeatMaxIterations` | `integer \| null` | until only: how many times the block may run before the step fails with REPEAT_UNTIL_LIMIT_REACHED. Null or omitted means 20. |
| `repeatSource` | `"times" \| "file" \| "elements" \| "until"` | What the block iterates over: times (value), file (projectArtifactId), elements (selectorsPresets) or until (assertion* fields and selectorsPresets, as in an ifCondition step; the condition is checked before every iteration and the loop ends once it is met). When omitted: file if projectArtifactId is set, otherwise the current source of an existing step, or times for a new one. |
| `selectorsPresets` | `array<object>` | elements: selectors of the elements to iterate over. until: selectors of the element the condition checks. |
| `value` | `string` | times only: number of iterations, a whole number from 1 to 1000 or a {{variable}}. |
