By default, Ramp sets the playback order of the Canvases in a given Manifest to the same order of the `itesm` list. According to [IIIF Presentation 3.0 API](https://iiif.io/api/presentation/3.0/#54-range), a Manifest author can set a different order with a top-level Range in `structures` by using the `behavior: ["sequence"]`. Also, a Manifest can have more than one of these Ranges, for example one for the oder the media files in Canvases were recorded in and one for the order they are intended to be played in.

From `@samvera/ramp` **next release** version, Ramp can read these different top-level Ranges with `behavior: ["sequence"]` and display the Canvases in different orders set in the Manifest, following the [IIIF Presentation 3.0 spec](https://iiif.io/api/presentation/3.0/#behavior);
- the first `sequence` Range is the default order
- the other `sequence` Ranges can be selected by the user

The following `structures` has two orders set for a Manifest with three Canvases (see the [IIIF Cookbook recipe](https://iiif.io/api/cookbook/recipe/0027-alternative-page-order/) for related image use-case):

```json
"structures": [
  {
    "id": "https://example.com/manifest/range/s1",
    "type": "Range",
    "behavior": ["sequence"],
    "label": { "en": ["Reverse sequence"] },
    "items": [
      { "id": "https://example.com/manifest/canvas/3", "type": "Canvas" },
      { "id": "https://example.com/manifest/canvas/2", "type": "Canvas" },
      { "id": "https://example.com/manifest/canvas/1", "type": "Canvas" }
    ]
  },
  {
    "id": "https://example.com/manifest/range/s2",
    "type": "Range",
    "behavior": ["sequence"],
    "label": { "en": ["Physical sequence"] },
    "items": [
      { "id": "https://example.com/manifest/canvas/1", "type": "Canvas" },
      { "id": "https://example.com/manifest/canvas/3", "type": "Canvas" },
      { "id": "https://example.com/manifest/canvas/2", "type": "Canvas" }
    ]
  },
  {
    "id": "https://example.com/manifest/range/0",
    "type": "Range",
    "label": { "en": ["Table of Contents"] },
    "items": [ ... ]
  }
]
```

#### Displaying and selecting an order

When a Manifest has at least one `sequence` Range, `MediaPlayer` adds a **Playback Order** menu button to the player's control bar. The menu lists:
1. each `sequence` Range, in the order it appears in `structures`, using its `label` (or `Sequence 1`, `Sequence 2`, ... when it has no label)
2. additional **Manifest order** menu item is added to the end of the list by Ramp, which refers to the order of the Manifest's `items`

On page load, the first `sequence` Range is selected by default, and the order label is displayed on top of the `StructuredNavigation` component. The player loads the first Canvas in that order, unless a start Canvas is set in Ramp using either the `IIIFPlayer` prop `startCanvasId` or the `start` property in the Manifest.

Try this with the [cross-Canvas Range sample Manifest](https://ramp.avalonmediasystem.org/?iiif-content=https://ramp.avalonmediasystem.org/manifests/prod/cross-canvas-range.json) in the demo site.

<img width="1071" height="531" alt="Screenshot 2026-12-14 at 4 21 34 PM" src="https://github.com/user-attachments/assets/a66be90c-85cb-44f2-92a3-0336cdf955be" />


When the user selects a different order,
- the player loads the first Canvas in the new order.
- a vanishing notice with the selected order label is displayed in the player.
- the selected order label in `StructuredNavigation` component is updated.

#### How the selected order is used?

- **Previous/next buttons** in the player move through the Canvases in the selected order. Their tooltips show the label of the Canvas they load, e.g. `Next: Side B`.
- **Auto-advance** loads the next Canvas in the selected order once the current Canvas ends.
- **`StructuredNavigation`** displays `Playing in the order of <order label>` above the structure, and:
  - when a `sequence` Range is selected: lists the Canvases in that Range, numbered in the order they play
  - when **Manifest order** is selected: displays the first top-level Range without a `sequence` behavior if available (e.g. `Table of Contents` in the above example)

#### Limitations

- Sequences are not read/displayed for playlist Manifests.
- A Canvas in a `sequence` Range that is not in the given Manifest's `items` is skipped.
