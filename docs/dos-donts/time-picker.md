# Time Picker

## Function & When to Use
Time Picker is a time input field for forms — the user can type a time directly or open a picker (popup on desktop, bottom sheet on mobile) by clicking/tapping the schedule icon and choose the time using a clock dial. It uses the **24-hour format only** (no AM/PM). Used for any time-only input such as appointment time, opening hours, or reminder time.

> Time Picker is for **time only**. If a date is also needed, use `DateTimePicker` (see Date Picker family) instead of combining this component with a `DatePicker`.

## Props Structure

| Prop | Type | Default | Description |
|---|---|---|---|
| `modelValue` | `string` (`"HH:mm"`) | — | Current value, used with `v-model` (controlled) |
| `defaultValue` | `string` (`"HH:mm"`) | — | Initial value for uncontrolled mode |
| `placeholder` | `string` | `'00.00'` | Placeholder text |
| `disabled` | `boolean` | `false` | Disables the input and the picker |
| `error` | `boolean` | `false` | Shows error styling |
| `className` | `string` | — | Additional CSS class |

> Unlike `Input`, Time Picker has **no** `type`, `labelLeft`/`labelRight`, or `iconLeft`/`iconRight` props. The only icon is the fixed `icon_schedule` on the right side, which opens the picker.

## Input States
| State | Appearance |
|---|---|
| Default | Light border, placeholder `00.00` (or the value, e.g. `17.45`), schedule icon on the right |
| Disabled | Gray filled background, muted text and icon, not interactive |
| Error | Red border |
| Focus | Blue border with a text cursor |

## Picker (Popup / Bottom Sheet)
The picker opens when the **schedule icon** is clicked/tapped. On mobile it appears as a **bottom sheet** (with a drag handle at the top); on larger screens it appears as a popup.

Structure from top to bottom:

1. **Title** — `Select Time`
2. **Time display** — two boxes, hour and minute, separated by `:` (shows `-- : --` when empty). The box currently being edited has a highlighted border.
3. **Clock dial** — a circular dial used to pick the hour or the minute.
4. **Actions** — `Cancel` and `Apply` buttons.

### Selection Steps
| Step | Display | Dial Values |
|---|---|---|
| Empty | `-- : --` | Hour dial is shown |
| Hour selected | e.g. `12 : --`, the hour box is highlighted | Hour dial: `0`–`23` (`0`–`11` on the outer ring, `12`–`23` on the inner ring) |
| Minute selected | e.g. `12 : 45`, both boxes filled | Minute dial: `00`–`55` in steps of 5 |

## Events — Important Differences
| Event | Payload | When It Fires |
|---|---|---|
| `update:modelValue` | `string` (`"HH:mm"`) | When the time value is committed, used for `v-model` |
| `change` | `string` (`"HH:mm"`) | When the time changes, intended for optional side effects (e.g. validation, API calls) |

> The value is committed when the user presses **Apply**. Pressing **Cancel** closes the picker and keeps the previous value. Use `change` for side-effect logic (async validation, tracking, etc.), not as the main data binding.

## ✅ Do
- Use `modelValue` + `v-model` for the general case (controlled); use `defaultValue` only for a deliberately uncontrolled case.
- Treat the value as a 24-hour `"HH:mm"` string (e.g. `"17:45"`) in your application logic.
- Use `error={true}` together with a separate error message outside the component (Time Picker itself doesn't display error text, just styling).
- Put side-effect logic (async validation, tracking, etc.) in the `change` listener.
- Leave the default placeholder (`00.00`) unless there's a specific localization requirement.
- Use `DateTimePicker` when a date and a time are needed together.

## ❌ Don't
- Don't use `modelValue` and `defaultValue` together — pick one (controlled or uncontrolled); mixing both creates ambiguity about the source of truth for the data.
- Don't use Time Picker for a duration or a time range — it selects a single point in time.
- Don't expect AM/PM — the component only supports the 24-hour format, so don't convert or parse the value as a 12-hour time.
- Don't set `disabled={true}` and `error={true}` together without a clear reason — this combination rarely makes UX sense (a disabled field usually doesn't need to show an error state).
- Don't rely on `error={true}` as the only validation — it is visual only; actual validation must still be controlled by application logic.

## Additional Context
- The input **displays** the time with a period separator (e.g. `17.45`, placeholder `00.00`), while the **stored value** uses a colon (`"17:45"`). Don't mix these up when parsing/formatting the value outside the component.
- On mobile, the picker is a bottom sheet to make the dial easier to use with touch; the content (title, time boxes, dial, Cancel/Apply) is the same as the popup version.
- The minute dial moves in steps of 5, so the dial itself can only select minutes such as `00`, `05`, `10`, and so on.