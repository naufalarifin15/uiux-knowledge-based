# Month Picker (Family)

## Function & When to Use
Month Picker is **a family of 2 separate components** in the package, not 1 component with variants. Use it when the user only needs to pick a **month and year** (no specific day). The two are distinguished by 1 dimension:

- **Range?** — selecting a single month, or a range of months (start–end)

| Component | Range | `modelValue` Type | Placeholder | Display Value | Popup Display |
|---|---|---|---|---|---|
| `MonthPicker` | No | `string` (`"YYYY-MM"`) | `MM/YYYY` | `12/2025` | 1 year header + 12-month grid |
| `MonthRangePicker` | Yes | `[string, string] \| null` (each `"YYYY-MM"`) | `MM/YYYY - MM/YYYY` | `06/2025 - 11/2025` | 1 or 2 month grids (see Popup Layout) |

> Choose the component based on whether one month or a period is needed — **don't** try to force `DatePicker` to mimic a month selection (e.g. picking any day and ignoring the day part); use `MonthPicker` directly instead.

## Popup Layout
Every popup consists of:

- **Year header** — a `Tahun` label with a year input that has up / down stepper arrows (e.g. `2025`). Changing the year does not change the selected value until a month is clicked.
- **Month grid** — 12 months in a 4 × 3 grid, using Indonesian short labels: `Jan`, `Feb`, `Mar`, `Apr`, `Mey`, `Jun`, `Jul`, `Agu`, `Sep`, `Okt`, `Nov`, `Des`.

| Component | Popup |
|---|---|
| `MonthPicker` | 1 year header + 1 month grid |
| `MonthRangePicker` (single grid) | 1 year header + 1 month grid, start and end are picked in the same grid |
| `MonthRangePicker` (dual grid) | 2 month grids side by side, each with its own year header (left = start, right = end), so a range can span different years |

## Month Cell States
| Visual | Meaning |
|---|---|
| Light-blue pill | Single selected month (`MonthPicker`), or the hovered / current month |
| Dark-blue filled pill | Start month and end month of a range |
| Light-gray band | Months between the start and the end of the range |
| Plain text | Unselected month |

## Props (same across both components)
| Prop | Type | When to Use |
|---|---|---|
| `v-model` / `modelValue` | Differs per component (see table above) | Binds the selected month/range value |
| `state` | `'default'` \| `'disabled'` \| `'error'` \| `'focus'` | Visual state of the input field — same pattern as in Date Picker/Checkbox |
| `placeholder` | `string` | Default differs per component (see table above) |
| `className` | `string` | Additional CSS class on the root element |

## Input States
Both components share the same 5 input states:

| State | Appearance |
|---|---|
| Default | Light-gray border, placeholder text, calendar icon on the right |
| Disabled | Gray filled background, muted text and icon, not interactive |
| Error | Red border |
| Focus / Hover | Blue border |
| Focus (open) | Blue border with the popup displayed below the input |

## Events — Important Differences Between Components
Both components have an `update:modelValue` event (for `v-model`) and a `change` event, **but the `change` timing differs**:

| Component | When `change` Fires |
|---|---|
| `MonthPicker` | Every time a month is selected |
| `MonthRangePicker` | After the **end** month of the range is selected (not when the start month is selected) |

> For `MonthRangePicker`, don't assume `change` fires twice (once per month) — this event only fires **after the full range has been selected**.

## ✅ Do
- Use `MonthPicker` for a single month and year input where the day is irrelevant (e.g. card expiry, billing month, payroll period).
- Use `MonthRangePicker` when the user needs to select a period of months (e.g. a "from–to" monthly report filter).
- Use the dual-grid layout of `MonthRangePicker` when ranges often cross a year boundary (e.g. `Nov 2025 – Mar 2026`), so both years are visible at once.
- For `MonthRangePicker`, listen for `change` (not `update:modelValue`) when the logic that runs should only fire after the full range has been selected (e.g. triggering a report data fetch).
- Set `state="error"` when validation fails (e.g. a required month field is empty), consistent with the `state` pattern in other form components.
- Use `state="disabled"` to block interaction, and keep the value visible when it already has one.

## ❌ Don't
- Don't use `DatePicker` and ignore the day part to represent a month — use `MonthPicker`, which stores a consistent `"YYYY-MM"` value.
- Don't use `MonthPicker` when a specific day is needed — use `DatePicker` instead.
- Don't assume the `modelValue` format matches the displayed text — the input **displays** `MM/YYYY`, but the **stored** value is ISO-style `"YYYY-MM"`. Don't mix these up when parsing/formatting the value outside the component.
- Don't listen for `update:modelValue` to trigger logic that should wait for a full range — in `MonthRangePicker`, `update:modelValue` may fire earlier for v-model syncing purposes before the range is actually complete; use `change` for that instead.
- Don't mix in manual placeholder formats that differ from the package default (`MM/YYYY`, `MM/YYYY - MM/YYYY`) unless there's a specific localization requirement.

## Additional Context
- The year stepper in the header only navigates the visible year; it doesn't commit a value by itself.
- For both components, `state` is purely visual (same pattern as other components) — make sure actual form validation is still controlled by application logic, not relying on `state="error"` as the sole indicator.
- For the range variant, the selected start must be earlier than or equal to the end. If the user picks an end month earlier than the start, the application should decide whether to swap the values or reject the selection.