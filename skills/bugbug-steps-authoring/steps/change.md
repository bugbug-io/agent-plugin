# change

## Description

Change the value of the targeted element.

Common payload fields are documented in [Common step fields](_common-fields.md).

## Required Fields

| Field | Type | Description |
| --- | --- | --- |
| `value` | `string` | Value to set on the target element. |

## Optional Fields

| Field | Type | Description |
| --- | --- | --- |
| `hasSecretValue` | `boolean` | Whether to mask the value in the app. API responses retain the stored value. |
| `selectorsPresets` | `array<object>` | Element selector presets required by element-targeting steps variants. |
