# Common step fields

These fields are shared by BugBug create-step payloads. Step-specific docs reference this file instead of repeating the shared payload contract.

## Required Fields

| Field | Type | Description |
| --- | --- | --- |
| `type` | `string` | Step type discriminator. Use the step type named by the current step reference. |
| `atIndex` | `number \| null` | Zero-based insert position within the group. null adds the step at the end of the group, or for a step with blockId at the end of that block. With blockId it must fall inside that block; without blockId it cannot split a block. |
| `groupId` | `string \| null` | Owning group UUID for the step. |

## Optional Fields

| Field | Type | Description |
| --- | --- | --- |
| `blockId` | `string \| null` | Id of the existing block step (ifCondition or repeat) this step belongs to. Create the block step first and pass the id it returned, in a later call. Null or omitted for steps outside a block. Blocks cannot be nested. |
| `continueOnFailure` | `boolean` | Whether the run should continue after a fail. |
| `isActive` | `boolean` | Whether the step is enabled. |
| `name` | `string \| null` | Human-readable step name. |
| `notes` | `string \| null` | Optional step notes. |
| `runTimeout` | `number \| null` | Maximum execution time in seconds before the step times out. If not defined, default project settings will be used. |
| `sleep` | `number \| null` | Delay in seconds before running the step. If not defined, default project settings will be used. |
| `waitingConditions` | `array<object>` | Waiting conditions evaluated around the step. **Omit when creating a step** — BugBug materializes the correct defaults for the step type. See [Waiting conditions](#waiting-conditions). |

## Waiting conditions

Omit `waitingConditions` when creating a step. Every step type has a canonical set of defaults, and BugBug materializes them automatically when the field is absent. Those defaults are what the recorder and the webapp produce, so an omitted field is the correct, fully-configured result — not an empty one.

Do not hand-author this field:

- Choosing conditions requires runtime knowledge of the page (what animates, what stays covered, what the network does) that is not available when authoring a payload.
- A partial payload silently replaces the whole set, dropping defaults the step needs.
- Malformed entries produce steps that cannot be saved in the webapp step editor.

Sending `[]` is not the same as omitting: an empty array means "no waiting conditions at all" and skips the defaults.

This applies to creation only. When updating an existing step the defaults are already in place, so `waitingConditions` is accepted and forwarded — send it when the user asks to change how a step waits. A patch replaces the whole set, so include every condition the step should keep, not just the ones being changed.

# click

## Description

Perform a click on the targeted element.

## Required Fields

| Field | Type | Description |
| --- | --- | --- |
| `interactionPosition` | `"smart" \| "custom" \| "topLeft" \| "topCenter" \| "topRight" \| "middleLeft" \| "middleCenter" \| "middleRight" \| "bottomLeft" \| "bottomCenter" \| "bottomRight"` | Click position relative to the target element. |
| `selectorsPresets` | `array<object>` | Target selectors used to locate the element. |

## Optional Fields

| Field | Type | Description |
| --- | --- | --- |
| `modifierKeys` | `array<"ctrl" \| "shift" \| "alt" \| "meta">` | Keyboard modifier keys held during the action. Use an empty array to clear modifiers. |

# type

## Description

Type text into the targeted element.

## Required Fields

| Field | Type | Description |
| --- | --- | --- |
| `value` | `string` | Text to type. |

## Optional Fields

| Field | Type | Description |
| --- | --- | --- |
| `hasSecretValue` | `boolean` | Whether to mask the value in the app. API responses retain the stored value. |
| `selectorsPresets` | `array<object>` | Element selector presets required by element-targeting steps variants. |

# assert

## Description

Create an assertion step.

## Required Fields

| Field | Type | Description |
| --- | --- | --- |
| `assertionExpectedValue` | `string \| null` | Expected assertion value when applicable. Boolean properties (exist, notExist, visible, notVisible, checked, notChecked, disabled, notDisabled, hasNotAttribute, hasClass, hasNotClass, mediaLoaded) require the string "true" or "false". |
| `assertionProperty` | `"checked" \| "count" \| "customJavaScript" \| "exist" \| "notChecked" \| "notExist" \| "notVisible" \| "textContent" \| "hasAttribute" \| "hasNotAttribute" \| "value" \| "visible" \| "pageTitle" \| "pageShowsText" \| "pageDoesNotShowText" \| "pageUrlIs" \| "downloadStarted" \| "variableValue" \| "clipboardValue" \| "disabled" \| "notDisabled" \| "hasStyle" \| "hasClass" \| "hasNotClass" \| "seoTag" \| "urlQueryParam" \| "mediaLoaded" \| "requestResponse"` | Assertion property to inspect, for example text or value. |
| `assertionType` | `"contain" \| "equal" \| "greaterThan" \| "lessThan" \| "match" \| "notContain" \| "notEqual" \| "notMatch" \| "any"` | Assertion operator used by BugBug. |
| `selectorsPresets` | `array<object>` | Target selectors used by the element-related assertion. |

## Optional Fields

| Field | Type | Description |
| --- | --- | --- |
| `assertionAttributeName` | `string \| null` | Target name of attribute, style, class, meta tag, query parameter and request response assertions. |
| `assertionCaseInsensitive` | `boolean \| null` | Ignore letter case in text comparisons. Null uses legacy behavior; omitted updates keep the current setting. |
| `assertionJavaScript` | `string \| null` | Custom JavaScript of the assertion. Required when assertionProperty is customJavaScript. |
| `assertionVariableName` | `string \| null` | Variable checked by the assertion. Required when assertionProperty is variableValue. |

# goto

## Description

Navigate the browser to a URL.

## Required Fields

| Field | Type | Description |
| --- | --- | --- |
| `url` | `string` | Absolute URL to open. |

## Optional Fields

| Field | Type | Description |
| --- | --- | --- |
| `selectorsPresets` | `array<object>` | Element selector presets required by element-targeting steps variants. |
