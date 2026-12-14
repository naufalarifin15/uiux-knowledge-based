# Bubble (Family)

## Function & When to Use
Bubble is **a family of 3 building blocks** for chat messages, not 1 component with variants:

| Component | Role |
|---|---|
| `Bubble` | The message container (the "bubble" shape or plain text area). Holds any content inside it |
| `MessageMeta` | The info row under a message: action buttons, time, and delivery status |
| `VoiceNote` | A voice message player (play button, waveform, countdown time) |

`Bubble` is a **block component**: the content inside is free (text, link button, reply quote, media grid, file attachment, voice note, deleted message, or custom content), and it is usually composed together with an avatar, a user name, and a `MessageMeta`.

> Use `Bubble` as the container for any chat message. **Don't** create a custom message container that re-implements the background, radius, or sender alignment.

---

# Bubble

## Variants
`Bubble` is distinguished by 3 properties: **Sender**, **Style**, and **Theme**. Only the 5 combinations below are valid.

| # | Sender | Style | Theme | Appearance |
|---|---|---|---|---|
| 1 | `received` | `plain` | `none` | No background, text only |
| 2 | `received` | `bubble` | `gray` | Light-gray filled bubble |
| 3 | `received` | `bubble` | `brand` | White bubble with a light border |
| 4 | `sent` | `bubble` | `gray` | Darker-gray filled bubble |
| 5 | `sent` | `bubble` | `brand` | Brand-tinted (light blue) filled bubble |

## Props
| Prop | Type | Default | When to Use |
|---|---|---|---|
| `sender` | `'received'` \| `'sent'` | `'received'` | Whether the message comes from the other party or from the current user |
| `style` | `'plain'` \| `'bubble'` | `'bubble'` | `plain` renders text without a bubble background |
| `theme` | `'none'` \| `'gray'` \| `'brand'` | `'gray'` | Color theme of the bubble. `none` is only used with `plain` |
| `showAvatar` | `boolean` | `true` | Shows or hides the avatar next to the message |
| `showUserName` | `boolean` | `true` | Shows or hides the sender's name above the message |
| `className` | `string` | — | Additional CSS class on the root element |

## Content (Slot)
The content area is free. Typical content seen in the design:

| Content | Description |
|---|---|
| Text | Plain message text |
| Text + Link Button | Text followed by a link button with an arrow (e.g. `Link Button >`) |
| Reply | A quoted card (sender name + replied text) shown above the message text |
| Media | A `MediaGrid` (image/video), including the `+N` overflow layout |
| File | A file card with icon, file name, file size, and a close (`×`) button |
| Voice Note | A `VoiceNote` player |
| Deleted Message | An italic "Pesan ini dihapus" text with a blocked icon |
| Custom Content | Any other combination (e.g. custom text + deleted message + reply + link button) |

### Content Rules
- **Voice Note must be alone in its bubble** — no other content (text, reply, link, etc.) may be placed in the same bubble.
- **Deleted Message must be alone in its bubble** — no other content may be placed in the same bubble.
- All other content types can be combined freely inside one bubble.

## Anatomy of a Message Block
From top to bottom, a full message block consists of:

1. **Avatar** (left) — circular, shows the user's initials (e.g. `AA`). Controlled by `showAvatar`.
2. **User name** — colored text (e.g. `dr. Antonia Anna Lukito, SpJP`). Controlled by `showUserName`.
3. **Bubble** — containing the content.
4. **Message Meta** — action buttons and time/status under the bubble.

---

# MessageMeta

`MessageMeta` consists of **2 independent parts**:

| Part | Content | Default |
|---|---|---|
| **Actions** | A group of small icon buttons. Default: Copy, Like (thumbs up), Edit (pencil) | Copy, Like, Edit |
| **Info** | Time (e.g. `10:01`) and, for sent messages, the delivery status | Time only / time + status |

Each part has its own boolean prop, so you can show **either one, both, or hide both**.

## Props
| Prop | Type | Default | When to Use |
|---|---|---|---|
| `showActions` | `boolean` | `true` | Shows or hides the action buttons |
| `showInfo` | `boolean` | `true` | Shows or hides the time and status |
| `actions` | `Action[]` | Copy, Like, Edit | Custom list of actions, so a project can set its own actions. The default matches the design |
| `time` | `string` | — | The time text (e.g. `"10:01"`) |
| `status` | `'none'` \| `'sending'` \| `'sent'` \| `'delivered'` \| `'read'` \| `'failed'` | `'none'` | Delivery status. **Only for `sent` messages** |
| `className` | `string` | — | Additional CSS class on the root element |

## Status
| Status | Display |
|---|---|
| `none` | Time only |
| `sending` | Time + clock icon |
| `sent` | Time + single gray check |
| `delivered` | Time + double gray check |
| `read` | Time + double blue check |
| `failed` | Red warning icon + the text `Gagal dikirim` |

> Status (`sending`, `sent`, `delivered`, `read`, `failed`) is **only owned by the sender** (`sender="sent"`). For `received` messages, `MessageMeta` shows only the time (`status="none"`).

## Events
| Event | When It Fires |
|---|---|
| `action` | An action button is clicked. Payload contains the action identifier (e.g. `copy`, `like`, `edit`) |

---

# VoiceNote

`VoiceNote` is a voice message player: a circular play/pause button, a waveform with a progress marker, and a time label.

## Props
| Prop | Type | Default | When to Use |
|---|---|---|---|
| `state` | `'idle'` \| `'play'` | `'idle'` | `idle`: not playing, the button shows a **play** icon. `play`: playing, the button shows a **pause** icon |
| `duration` | `number` | — | Total length of the voice note |
| `currentTime` | `number` | `0` | Current playback position |
| `className` | `string` | — | Additional CSS class on the root element |

## Time Display
The time label **counts down** — it shows the **remaining** time (`duration − currentTime`), not the elapsed time. For example, a 02:12 voice note shows `02:12` before playing and counts down toward `00:00` while playing.

## Waveform
- The part of the waveform that has been played is shown in the dark brand color, and the rest is shown in a light tint.
- A dot marks the current playback position.

## Events
| Event | When It Fires |
|---|---|
| `play` | The user presses the play button |
| `pause` | The user presses the pause button |

---

## ✅ Do
- Use the 5 defined `sender` + `style` + `theme` combinations for `Bubble`.
- Use `sender="sent"` for the current user's messages and `sender="received"` for the others.
- Put a `VoiceNote` alone inside its own bubble.
- Put a Deleted Message alone inside its own bubble.
- Combine text, reply, link button, media, and file freely in one bubble when needed.
- Set `showAvatar` and `showUserName` to `false` for consecutive messages from the same sender, or in one-to-one chats where the identity is obvious.
- Use `showActions` and `showInfo` to choose between showing one, both, or neither part of `MessageMeta`.
- Pass a custom `actions` list when a project needs different actions; keep the default (Copy, Like, Edit) when there is no specific need.
- Use `status` only on `sent` messages.

## ❌ Don't
- Don't add text, reply, link, or any other content into a bubble that contains a `VoiceNote`.
- Don't add other content into a bubble that contains a Deleted Message.
- Don't show a delivery status (`sending`, `sent`, `delivered`, `read`, `failed`) on `received` messages.
- Don't combine `style="plain"` with `sender="sent"` or with `theme="gray"`/`"brand"`, and don't use `theme="none"` with `style="bubble"` — only the 5 variants in the table are valid.
- Don't display `VoiceNote` time as elapsed time — it must count down to the remaining time.
- Don't build a custom bubble container with your own background and radius — use `Bubble`.

## Additional Context
- `showAvatar`, `showUserName`, `showActions`, and `showInfo` are display toggles only; they don't change the message data.
- The default actions (Copy, Like, Edit) follow the design, but they are a default only — projects can configure their own actions through `actions`.
- `status="failed"` replaces the normal time/status display with the red `Gagal dikirim` message, so make sure the application also offers a way to retry sending if needed.
- The status values come from the sender's side of the conversation; the application is responsible for updating `status` as the message moves from `sending` to `sent`, `delivered`, and `read`.