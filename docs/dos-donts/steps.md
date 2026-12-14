# Steps (Family)

## Function & When to Use
Steps is **a family of 3 building blocks** for showing progress through a sequence of stages (e.g. a multi-step form, an order flow, an onboarding process). It is not 1 component with variants:

| Component | Role |
|---|---|
| `Steps` | The full stepper. Arranges the indicators and connectors, and decides each step's status from the current step |
| `StepsIndicator` | A single circle (number or icon) with an optional text label below it |
| `StepsConnector` | The line that links two neighboring indicators |

> Use `Steps` for the normal case. Use `StepsIndicator` and `StepsConnector` on their own only when a custom layout is really needed — **don't** hand-build a stepper by repeating circles and lines when `Steps` already does it.

---

# StepsIndicator

## Variants
`StepsIndicator` is distinguished by 2 independent properties: **Type** and **Step** (status).

### Type
| Type | Content inside the circle |
|---|---|
| `number` | The step number (e.g. `2`, `6`) |
| `icon` | An icon. The icon can be replaced per step to fit the purpose of the step |

### Step (Status)
| Step | Appearance | Label Color |
|---|---|---|
| `default` | White circle with a light border (not reached yet) | Muted gray |
| `progress` | Light-blue filled circle with a blue border (current step) | Dark |
| `done` | Dark-blue filled circle with a white content (completed) | Dark |

## Done Content
- For both `number` and `icon` types, a `done` step shows **`icon_check`** by default.
- This is only the default — the done content can be customized per step when the project needs it (e.g. keeping the step's own icon on a done step).

## Props
| Prop | Type | Default | When to Use |
|---|---|---|---|
| `type` | `'number'` \| `'icon'` | `'number'` | Whether the circle shows a number or an icon |
| `step` | `'default'` \| `'progress'` \| `'done'` | `'default'` | The status of this step |
| `number` | `number` | — | The number shown when `type="number"` |
| `icon` | `Component` | — | The icon shown when `type="icon"` |
| `doneIcon` | `Component` | `icon_check` | Replaces the content shown when `step="done"` |
| `text` | `string` | — | The label under the circle |
| `showText` | `boolean` | `true` | Shows or hides the label under the circle |
| `className` | `string` | — | Additional CSS class on the root element |

---

# StepsConnector

## Variants
| Type | Appearance | Meaning |
|---|---|---|
| `default` | Thin light-gray line | The next step has not been reached yet |
| `progress` | Dark-blue line | The next step has been reached (done or current) |

## Props
| Prop | Type | Default | When to Use |
|---|---|---|---|
| `type` | `'default'` \| `'progress'` | `'default'` | Color of the line |
| `className` | `string` | — | Additional CSS class on the root element |

---

# Steps

`Steps` combines indicators and connectors, and calculates the status of every step from the current step.

## Props
| Prop | Type | Default | When to Use |
|---|---|---|---|
| `items` | `StepItem[]` | — | The list of steps. The number of steps is not fixed, it follows the length of this array |
| `current` | `number` | `0` | Index of the current step (0-based) |
| `type` | `'number'` \| `'icon'` | `'number'` | Type for all indicators |
| `showText` | `boolean` | `true` | Shows or hides the labels under all indicators |
| `className` | `string` | — | Additional CSS class on the root element |

### `StepItem`
| Field | Type | Description |
|---|---|---|
| `text` | `string` | Label under the indicator |
| `icon` | `Component` (optional) | Icon for this step when `type="icon"` |
| `doneIcon` | `Component` (optional) | Overrides the default `icon_check` when this step is done |

## How Status Is Determined
Based on `current`:

| Step position | Indicator `step` | Connector before it |
|---|---|---|
| Before `current` | `done` | `progress` |
| At `current` | `progress` | `progress` |
| After `current` | `default` | `default` |

Example with 3 steps and `current = 1`: the first step is `done`, the second is `progress`, the third is `default`; the connector between step 1 and 2 is `progress`, and the connector between step 2 and 3 is `default`.

## Usage Examples

### Number type, with text
```vue
<Steps
  :current="1"
  :items="[
    { text: 'First' },
    { text: 'Second' },
    { text: 'Third' },
  ]"
/>
```
First shows `icon_check` (done), Second shows `2` (progress), Third shows `3` (default).

### Icon type, with custom icons
```vue
<Steps
  type="icon"
  :current="1"
  :items="[
    { text: 'First', icon: IconDocument },
    { text: 'Second', icon: IconBox },
    { text: 'Third', icon: IconLayers },
  ]"
/>
```
Each step shows its own icon. Add `doneIcon` on an item if a done step should show something other than `icon_check`.

### Without text
```vue
<Steps :current="1" :showText="false" :items="[{}, {}, {}]" />
```
Only the circles and connectors are shown. Works for both `number` and `icon` types.

### Different number of steps
```vue
<Steps
  :current="2"
  :items="[
    { text: 'Data' },
    { text: 'Address' },
    { text: 'Payment' },
    { text: 'Confirm' },
  ]"
/>
```
Any number of steps can be used; the connectors are added automatically between them.

---

## ✅ Do
- Use `Steps` to show a clear, ordered sequence of stages where the user's position matters.
- Choose `type="number"` when the order matters most, and `type="icon"` when each step has a recognizable meaning.
- Replace the icon per step when `type="icon"`, so each step is easy to identify.
- Keep the labels short (one or two words), so they fit under the indicator.
- Set `showText` to `false` when the space is limited or the steps are self-explanatory.
- Drive the status through `current` and let `Steps` derive the `done` / `progress` / `default` statuses and connector types.
- Use `doneIcon` only when a done step really needs to look different from the default `icon_check`.

## ❌ Don't
- Don't set the `step` of each indicator and the `type` of each connector by hand when `Steps` can calculate them from `current`.
- Don't mix `number` and `icon` types inside one `Steps` — keep the type consistent across all indicators.
- Don't use `Steps` for non-sequential navigation (e.g. tabs or a menu) — use a tab or navigation component instead.
- Don't use very long labels; they can overlap with the neighboring step labels.
- Don't use `Steps` with only 1 step — a stepper only makes sense with 2 or more steps.
- Don't rely on color alone to communicate progress — the number, the icon, and the check mark also communicate the status.

## Additional Context
- `showText` is a boolean display toggle only; it doesn't change the step data.
- `Steps` only **displays** progress. Moving to the next or previous step (and validating before moving) is controlled by application logic, by updating `current`.
- The connector color follows the step it leads to: it turns `progress` as soon as the next step is reached (current or done).