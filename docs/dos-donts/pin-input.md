# Pin Input

## Function & When to Use
Pin is a segmented input where each character gets its own box. It is used for short codes that the user types in character by character, such as an OTP (one-time password), a PIN, a verification code, or a password-like code. The number of boxes is adjustable to fit the needs of the project.

> Use `Pin` for short, fixed-length codes. For free-length text (names, emails, long passwords), use `Input` instead.

## Variants
`Pin` is distinguished by 2 properties: **State** and **Type**. Every combination is available.

### State
| State | Appearance |
|---|---|
| `default` | Light-blue border, white background |
| `disabled` | Gray filled background, muted content, not interactive |
| `error` | Red border |
| `focus` | Blue border with a text cursor in the active box |

### Type
| Type | Box Content |
|---|---|
| `placeholder` | Empty box (nothing typed yet) |
| `value` | The typed character (e.g. `8`) |
| `masking` | A dot (`•`) in place of the typed character, for private codes |

## Props
| Prop | Type | Default | Description |
|---|---|---|---|
| `modelValue` | `string` | — | Current value (all boxes joined), used with `v-model` |
| `length` | `number` | `4` | Number of boxes. Adjust to the needs of the project (e.g. `4` for a PIN, `6` for an OTP) |
| `masked` | `boolean` | `false` | Hides the typed characters behind dots. Use for private codes |
| `state` | `'default'` \| `'disabled'` \| `'error'` \| `'focus'` | `'default'` | Visual state |
| `className` | `string` | — | Additional CSS class on the root element |

## Masking
- When `masked` is `true`, the typed character is replaced by a dot.
- The dot is **native** — it uses the default mask character of the user's OS or browser. It is not a custom-drawn dot, so its exact look can differ slightly between platforms.

## Events — Important Differences
| Event | Payload | When It Fires |
|---|---|---|
| `update:modelValue` | `string` | Every time a character is entered or removed, used for `v-model` |
| `change` | `string` | When the value changes, intended for optional side effects (e.g. validation, API calls) |

> `update:modelValue` fires on **every character**, so don't put heavy logic (e.g. verifying the code with an API call) in that listener. Check the value length in `change` and only verify once the code is complete.

## ✅ Do
- Set `length` to match the exact length of the code (e.g. `6` for a 6-digit OTP).
- Use `masked` for private codes such as a PIN or password, and leave it off for public codes such as an OTP sent by SMS or email.
- Use `state="error"` together with a separate error message outside the component (e.g. "Incorrect code"), since `Pin` itself doesn't display error text.
- Use `state="disabled"` while the code can't be entered (e.g. during verification or a resend cooldown).
- Verify the code only after all boxes are filled (the value length equals `length`).
- Put side-effect logic (verification, tracking, etc.) in the `change` listener.

## ❌ Don't
- Don't use `Pin` for long or variable-length text — use `Input`.
- Don't draw your own dot or use a different character for masking; the mask is native to the OS/browser.
- Don't put heavy operations (API calls, complex validation) in `update:modelValue` — it fires on every character.
- Don't use `masked` for codes that the user needs to read back and double-check, such as an OTP they copy from a message.
- Don't set `state="disabled"` and `state="error"` together — `state` only holds one value, and a disabled field rarely needs an error style.
- Don't rely on `state="error"` as the only validation — it is visual only; actual validation must still be controlled by application logic.

## Additional Context
- `state="focus"` is the visual style of the active box; in normal use focus happens automatically when the user clicks or tabs into a box.
- `masked` only affects how the value is displayed; the value in `modelValue` is still the real, unmasked string. Don't log or store it carelessly for private codes.
- Because the dot comes from the OS/browser, don't assume a specific size or shape of the mask character when designing around it.