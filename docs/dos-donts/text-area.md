# Textarea

## Function & When to Use
Textarea is for multi-line text input (plain text, not HTML like Text Editor). Used for notes/descriptions longer than 1 line that don't need rich formatting (e.g. patient complaints, short notes) — if formatting is needed (bold, lists, etc.), use Text Editor instead of Textarea.

## Resize Behavior
The `resize` prop controls how the height (and width) of the field behaves:

| Value | Behavior | When to Use |
|---|---|---|
| `'vertical'` (default) | The user can drag to resize the field vertically | Most general cases |
| `'horizontal'` | The user can drag to resize the field horizontally | Rare cases where the width needs to be adjustable |
| `'both'` | The user can drag to resize the field in both directions | Rare cases where both dimensions need to be adjustable |
| `'none'` | The user can't resize the field. It has 2 variants, see below | Tight/fixed layouts, or fields whose height should be controlled by the component instead of the user |

### Variants of `resize="none"`
`resize="none"` has 2 variants, chosen with the `fitContent` prop:

| `fitContent` | Behavior | When to Use |
|---|---|---|
| `false` (default) | The field has a fixed size. When the text is longer than the visible area, the overflowing text is shown with an ellipsis (`…`) | Tight/fixed layouts (e.g. inside a small card) where the field must keep its size |
| `true` | The field height automatically follows the amount of text — it grows as the user types more lines and shrinks when lines are removed. All the text stays visible, with no ellipsis and no manual resizing | Notes/descriptions where the user should always see everything they typed, in layouts that can grow vertically |

> The existing behavior (fixed size with ellipsis) is unchanged and stays the default — `fitContent` is an additional variant inside `resize="none"`.

## Props Structure

| Prop | Type | Default | Description |
|---|---|---|---|
| `modelValue` | `string` | — | Current value, used with `v-model` |
| `label` | `string` | — | Label above the textarea |
| `placeholder` | `string` | — | Placeholder text |
| `error` | `boolean` | `false` | Shows error styling |
| `errorMessage` | `string` | — | Error message displayed **below the field** — different from most other form components, which don't have a built-in error message slot |
| `disabled` | `boolean` | `false` | Disables interaction |
| `resize` | `'none'` \| `'both'` \| `'horizontal'` \| `'vertical'` | `'vertical'` | Resize behavior (CSS `resize` property). See **Resize Behavior** above |
| `fitContent` | `boolean` | `false` | Makes the field height follow its content. **Only applies when `resize="none"`**, ignored for other `resize` values |
| `rows` | `number` | `4` | Number of visible lines initially. With `fitContent`, this is the starting (minimum) height before the field grows |
| `maxLength` | `number` | — | Character count limit |
| `autoFocus` | `boolean` | — | Auto-focuses when the component mounts |

## Events
| Event | Payload | When It Fires |
|---|---|---|
| `update:modelValue` | `string` | For `v-model` binding |
| `input` | `Event` | Every keystroke — the payload is a native Event, useful when extra detail is needed (e.g. cursor position) |
| `focus` | `FocusEvent` | The field gains focus |
| `blur` | `FocusEvent` | The field loses focus |

## ✅ Do
- Use `errorMessage` (not just the `error` boolean) to always include a clear error message — this component **already has a built-in slot** for that, so there's no need to manually build a separate error message element like in some other components.
- Set `resize="none"` when the textarea sits in a tight/fixed layout (e.g. inside a small card) so the user can't resize it in a way that breaks the layout; leave the default `'vertical'` for most general cases.
- Set `resize="none"` together with `fitContent={true}` when the user should always be able to see all the text they typed without scrolling or dragging the field, and the layout has room for the field to grow.
- Use `rows` together with `fitContent` to set the starting height (e.g. `rows={2}` for a field that starts small and grows as needed).
- Set `maxLength` for fields with a clear business limit (e.g. a short note capped at 500 characters) — and consider manually showing a remaining-character counter in the UI when `maxLength` is set, since the component doesn't show an automatic counter.
- Match `rows` to the expected content length (e.g. `rows={2}` for a short note, `rows={6}` for a long description) — don't always use the default `4` without considering the context.
- Use `autoFocus` carefully, only for pages/modals genuinely dedicated to this field as the main focus (e.g. an "Add Note" modal with just 1 main field) — don't use it carelessly in a form with many fields, as it can disrupt the user's navigation flow (especially for screen reader users).

## ❌ Don't
- Don't use Textarea for content that needs formatting (bold, lists, headings) — use Text Editor for that instead, Textarea is purely plain text.
- Don't set `error={true}` without `errorMessage` — the component already provides a place for the error message, so take advantage of it to let the user know what's wrong, rather than just red styling with no explanation.
- Don't set `maxLength` without giving the user a visual indication of the remaining character count — the user could type a long entry and be caught off guard when it gets cut off without warning.
- Don't use `autoFocus` on more than 1 element within the same page — only 1 element should be auto-focused per page/modal.
- Don't use `fitContent={true}` in a fixed-height layout (e.g. a small card or a fixed-size panel) — the field will keep growing and push or overflow the content around it; keep the default `fitContent={false}` (fixed size with ellipsis) there instead.
- Don't use `fitContent={true}` for fields where very long input is expected and no `maxLength` is set — the field can grow indefinitely and make the page very long.
- Don't set `fitContent={true}` with a `resize` value other than `'none'` and expect it to work — it only applies to `resize="none"`, and there is no drag handle when the height is controlled by the content.

## Additional Context
- The `input` and `update:modelValue` events both fire on every keystroke — use `update:modelValue` for regular data binding (`v-model`), and `input` only when you need access to the native Event (e.g. for more advanced cursor/text-selection logic).
- With `fitContent={true}`, the height is recalculated every time the content changes, including when `modelValue` is set from outside (e.g. loading existing data into the field).
- The two variants of `resize="none"` solve different needs: the default (`fitContent={false}`) keeps the layout stable and trims what is visible (ellipsis), while `fitContent={true}` keeps all the text visible and lets the layout grow.