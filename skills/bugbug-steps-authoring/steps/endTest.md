# endTest

## Description

End the whole test with the chosen status. The remaining steps, including the steps after the component the step belongs to, are skipped. Put it inside an ifCondition block to end the test only when the condition is met. A failed status set by this step does not trigger auto-retry.

Common payload fields are documented in [Common step fields](_common-fields.md).

## Required Fields

| Field | Type | Description |
| --- | --- | --- |
| `endTestStatus` | `"passed" \| "failed" \| "skipped"` | Final status an endTest step sets on the whole test run: passed, failed or skipped. |

## Optional Fields

| Field | Type | Description |
| --- | --- | --- |
| `selectorsPresets` | `array<object>` | Element selector presets required by element-targeting steps variants. |
| `value` | `string \| null` | Optional reason shown in the results of the step. Supports {{variables}}. |
