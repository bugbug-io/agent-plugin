# Step type routing

| Intent | Step type | Selector? | Notes |
| --- | --- | --- | --- |
| Open a known URL in the current tab | `goto` | No | Use for deterministic navigation to an absolute URL. |
| Open a URL in a new tab | `newTab` | No | Use when the flow must preserve the current tab. |
| Open a linked file for content assertions | `openFileInViewer` | Yes | Target the file link. Opens the file in a new viewer tab; add assertion steps there. Requires the file viewer feature and Core or higher. |
| Move through browser history | `goBack`, `goForward` | No | Use only when browser history behavior is part of the flow. |
| Reload the current page | `reloadPage` | No | Use instead of `goto` when testing refresh behavior. |
| Close the active tab | `closeTab` | No | Use after flows that intentionally create extra tabs. |
| Switch tab, window, or frame context | `switchContext` | Optional | Use when the flow changes browsing context, such as switching to an iframe, another tab, or another window. Provide selectors for iframes. |
| Click an element | `click`, `dblClick`, `rightClick` | Yes | Pick the exact click gesture the user performs. |
| Press or release the mouse button | `mouseDown`, `mouseUp` | Yes | Use for drag-like or press-and-hold interactions that are not simple clicks. |
| Move the mouse to an element or viewport coordinate | `mouseMove` | Optional | Use `isTargetDocument: true` with `clientX` and `clientY` for viewport coordinates; otherwise provide element selectors and an interaction position. |
| Drag one element or coordinate to another | `dragAndDrop` | Yes | Provide selectors when dragging from or dropping onto elements; omit only for coordinate-based dragging. |
| Hover over an element | `hover` | Yes | Use when hover reveals UI or changes state. |
| Scroll the page or a container | `scroll` | Optional | Provide selectors when scrolling inside a container or toward a target element; omit for window-level scrolls. |
| Type text into a field | `type` | Yes | Use to simulate user typing in an input. |
| Set an input value directly | `change` | Yes | Use when the expected user action is value change, not keystroke behavior. |
| Clear a field | `clear` | Yes | Use instead of typing an empty string. |
| Select an option | `select` | Yes | Use to simulate user selection from a dropdown. |
| Paste clipboard content | `pasteFromClipboard` | Yes | Use when paste behavior is what the flow needs to cover; it acts on the active element. |
| Upload a file | `uploadFile` | Yes | Requires a file from the project Files library (`projectArtifactId`) and the targeted file input. Reuse an existing file (`bugbug.files.list` in `bugbug_run_code_in_sandbox`) before uploading a new one (`bugbug_files_upload`). |
| Feed the microphone or camera with a file | `mediaSource` | No | `mediaSourceKind` `audio` (WAV, MP3, OGG, M4A or FLAC, up to 60 s) or `video` (WebM/MP4); `projectArtifactId` from the project Files library, or omit it for the default fake device. It also plays into a microphone or camera the page already holds open, so place it where the app is ready to listen: after the step that opens the device and after any waiting step or assertion for its listening state. A clip plays once, then the microphone is silent; add another `mediaSource` step for each utterance. For voice assistants load `bugbug-tests-authoring` and read its voice assistant flows reference. |
| Set or deny the browser location | `geolocation` | No | `geolocationMode` `allow` with `geolocationLatitude`/`geolocationLongitude` (optional `geolocationAccuracy` in meters), or `deny`. Place it before the step that requests location. Overrides project-level defaults. |
| Answer a browser prompt | `answerPrompt` | No | Use for alert/prompt/confirm-style browser dialogs. |
| Check DOM, text, value, URL, or script result | `assert` | Optional | Use selectors for element assertions; omit for page, variable, clipboard, download, or custom page checks. |
| Branch based on a condition | `ifCondition` | Optional | Use selectors for element conditions; create the `ifCondition` step first, then its child steps in a later call with `blockId` = the id it returned. |
| Repeat steps a number of times, per file row, per matching element, or until a condition is met | `repeat` | Optional | Create the `repeat` step first, then its child steps in a later call with `blockId` = the id it returned (`atIndex: null` adds each one at the end of the block). `repeatSource` `times` uses `value` (a whole number 1–1000 or a `{{variable}}`), `file` uses `projectArtifactId` of a .txt or .csv file from the project Files library, `elements` uses `selectorsPresets` (one iteration per matching element), and `until` uses the `ifCondition` fields (`assertionProperty`, `assertionType`, ..., `selectorsPresets` for an element condition) plus `repeatMaxIterations` (1–1000, default 20) and `repeatIterationDelay` (0–300 seconds, default 1): the condition is checked before every iteration and the loop ends once it is met. Inside the block use `{{repeat.index}}` (0-based), `{{repeat.number}}` (1-based), `{{repeat.total}}` and `{{repeat.item}}` (csv column: `{{repeat.item.email}}`); they work only inside the block, where they hide any variable named `repeat`. No nesting: no `ifCondition` or `repeat` inside a `repeat`. Max 1000 iterations. Requires the repeat feature. |
| End the whole test early with a chosen status | `endTest` | No | `endTestStatus` `passed`, `failed` or `skipped` (required) and an optional reason in `value` (supports `{{variables}}`). Usually placed inside an `ifCondition` block. All later steps are skipped, also the ones after the component that contains it. `failed` does not trigger auto-retry. |
| Store a value for later use | `setLocalVariable` | Optional | Use selectors for element-sourced values; omit for literal or evaluated values. |
| Compare a stable component/region screenshot | `elementVisualRegression` | Yes | Prefer over full-page visual checks when possible. Provide `selectorsPresets` for the visual container being compared. |
| Compare the full page screenshot | `pageVisualRegression` | No | Use only when full-page visual coverage is necessary; full-page checks are more likely to be flaky. Do not provide element selectors. |
| Check the page for WCAG accessibility issues | `accessibilityCheck` | Optional | Provide `selectorsPresets` only with `accessibilityScope: element`; omit them for a whole-page scan. Place after the interaction that reveals the state to scan (logged in, modal open, form errors shown). Leave standard and threshold `null` to use project defaults. Requires the accessibility testing feature; checks are available on all plans, including Free. WCAG report downloads require a paid plan. |
| Run custom JavaScript | `execute` | No | Use only for complex interactions, setup, or extraction that do not fit another step type. |

## Hard rules
- Prefer the most specific step type that matches the user's action or check.
- Prefer `assert` over `execute` when checking page state, because assertions are
  clearer in test reports.
- Always prefer element-specific assertions and visual regression checks over
  page-level ones when the target is a specific component or region.
- Use `execute` only when no specific step type covers the interaction, setup, or
  data extraction.
