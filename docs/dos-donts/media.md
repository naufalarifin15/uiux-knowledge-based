# Media (Family)

## Function & When to Use
Media is **a family of 2 separate components** in the package, not 1 component with variants. Both display media that can be either an **image** or a **video**:

- **`MediaGrid`** — shows a collection of media as a compact grid inside a page/card (e.g. attachments in a post, report photos, documentation).
- **`MediaPreview`** — a full-screen viewer that opens when the user selects one media item from `MediaGrid`.

| Component | Role | Contains |
|---|---|---|
| `MediaGrid` | Thumbnail layout of 1 or more media | Image / video tiles, "+N" overflow tile |
| `MediaPreview` | Detail viewer for the selected media | Title, toolbar, main media, navigation arrows, description, thumbnail strip |

> `MediaGrid` and `MediaPreview` work together: clicking a tile in `MediaGrid` opens `MediaPreview` starting at that item. **Don't** build a custom lightbox on top of `MediaGrid`; use `MediaPreview` directly.

---

# MediaGrid

## Layout Variants
`MediaGrid` has **5 layouts**, chosen automatically based on the number of items passed in (not set manually).

| Items | Layout |
|---|---|
| 1 | Single large tile |
| 2 | 2 equal tiles side by side |
| 3 | 1 large tile on the left + 2 stacked tiles on the right |
| 4 | 2 × 2 grid |
| 5 or more | 2 × 2 grid, the last tile is covered by a dark overlay with the remaining count (e.g. `+3`) |

> For the 5+ layout, only the first 4 items are shown as tiles. The overlay count is the number of items **not shown** (`total − 4`).

## Media Types
| Type | Tile Display |
|---|---|
| `image` | The image, cropped to fill the tile |
| `video` | The video thumbnail with a play icon in the center |

Image and video can be mixed in the same grid.

## Props
| Prop | Type | When to Use |
|---|---|---|
| `items` | `MediaItem[]` (see below) | The list of media to display. Layout follows the length of this array |
| `className` | `string` | Additional CSS class on the root element |

### `MediaItem`
| Field | Type | Description |
|---|---|---|
| `type` | `'image'` \| `'video'` | Media type |
| `src` | `string` | URL of the image or video |
| `thumbnail` | `string` (optional) | Thumbnail URL, mainly for `video` |
| `title` | `string` (optional) | Title shown in `MediaPreview` |
| `description` | `string` (optional) | Description shown in `MediaPreview` when `showDescription` is on |

## Events
| Event | When It Fires |
|---|---|
| `click` | A tile is clicked. Payload includes the clicked item and its index |

> Clicking the `+N` overlay tile opens `MediaPreview` at the **4th item** (the first item behind the overlay is reachable using the preview's next arrow and thumbnail strip).

---

# MediaPreview

## Structure
| Area | Content |
|---|---|
| Header | Media title on the left, action toolbar on the right |
| Toolbar | Download, Rotate left, Rotate right, Zoom out, Zoom in, Close |
| Stage | The selected media, with a Previous and Next arrow on the left and right edges |
| Description | Text below the media (optional, see `showDescription`) |
| Thumbnail strip | All media as small thumbnails at the bottom; the active item has a highlighted border; video thumbnails show a play icon |

## Props
| Prop | Type | Default | When to Use |
|---|---|---|---|
| `items` | `MediaItem[]` | — | The full list of media, so the user can navigate between them |
| `v-model` / `modelValue` | `number` | `0` | Index of the currently selected media |
| `visible` | `boolean` | `false` | Controls whether the preview is open |
| `showRotate` | `boolean` | `true` | Shows or hides the Rotate left / Rotate right actions in the toolbar |
| `showDescription` | `boolean` | `true` | Shows or hides the media description below the media |
| `className` | `string` | — | Additional CSS class on the root element |

## Events
| Event | When It Fires |
|---|---|
| `update:modelValue` | The active media changes (via arrows, thumbnail click, or opening from the grid) |
| `close` | The Close button is clicked (or the preview is dismissed) |
| `download` | The Download button is clicked |

## Toolbar Actions
| Action | Behavior |
|---|---|
| Download | Downloads the currently active media |
| Rotate left / Rotate right | Rotates the active media by 90° counter-clockwise / clockwise. Only rendered when `showRotate` is `true` |
| Zoom out / Zoom in | Decreases / increases the zoom level of the active media |
| Close | Closes the preview |

---

## ✅ Do
- Use `MediaGrid` to show attachments or galleries compactly, and let the layout be determined by `items.length`.
- Pass image and video together in one `items` array when they belong to the same collection.
- Provide a `thumbnail` for every `video` item so the grid tile and thumbnail strip look consistent.
- Provide a `title` for each item, since it is displayed in the `MediaPreview` header.
- Set `showDescription` to `false` when items have no description, so the area below the media doesn't render empty.
- Set `showRotate` to `false` when rotation isn't relevant (e.g. product photos that must always stay upright, or collections made up mostly of videos).
- Use the same `items` array for `MediaGrid` and `MediaPreview` so the index passed on click matches the preview's `modelValue`.

## ❌ Don't
- Don't choose the grid layout manually or split `items` yourself to mimic a layout — the layout is derived from the number of items.
- Don't pass only the visible tiles to `MediaPreview` for the 5+ layout — pass the **full** list, otherwise the user can't browse the hidden items.
- Don't build a separate lightbox or modal for viewing media — use `MediaPreview`, which already provides navigation, zoom, rotate, and download.
- Don't use `MediaGrid` for a single, large hero image that needs custom sizing or captions — use a regular image element instead.
- Don't rely on `showRotate` / `showDescription` to protect data — they are display toggles only, not access control.

## Additional Context
- `showRotate` and `showDescription` are both **boolean** props that only affect what is rendered; they don't change the media data itself.
- The `+N` count is computed from `items.length`, so keep `items` in sync with what the user can actually browse in the preview.
- Rotation and zoom are view-only states of the preview; they are not saved back to the media file.