When there is structural properties (`structures`) present in the IIIF manifest, the relevant data is fed to the `StructuredNavigation` component via the central state management system. Therefore this component must always be wrapped by `IIIFPlayer`.
The following props were added to the component in `@samvera/ramp@v3.3.0` to add customization to the display of the `structures`.

---

### Props Explained

`StructuredNavigation` component accepts the following props to customize the UI when displaying collapsible structures;
- _showAllSectionsButton (Boolean)_: this has a default value of `false` and is _not required_. This allows to display the collapse/expand all sections button above the structure for manifests with collapsible structures. If the given Manifest doesn't have collapsible structures, this button will not be displayed event if it's turned on via this prop. _(supported from @samvera/ramp **3.3.0** onward)_
- _sectionsHeading (String)_: this has a default value of `Sections` and is _not required_. This allows to customize the text that is shown next to collapse/expand all sections button at the top of collapsible structures. This heading is only displayed when `showAllSectionsButton=true`. _(supported from @samvera/ramp **3.3.0** onward)_

---

### How to use the StructuredNavigation component?

Using with the IIIFPlayer with default props:
```jsx
import {
  IIIFPlayer,
  MediaPlayer,
  StructuredNavigation
} from '@samvera/ramp';
import 'video.js/dist/video-js.css';
import '@samvera/ramp/dist/ramp.css';

<IIIFPlayer manifestUrl=manifestUrl manifest=manifest>
    <MediaPlayer />
    <StructuredNavigation />
</IIIFPlayer>
```
<img width="591" alt="Screenshot 2024-11-18 at 2 21 28 PM" src="https://github.com/user-attachments/assets/f447739d-f033-4111-bc9f-632e8dba3463">

When `showAllSectionsButton` prop is turned on as follows;
```jsx
<IIIFPlayer manifestUrl=manifestUrl manifest=manifest>
    <MediaPlayer />
    <StructuredNavigation showAllSectionsButton={true} />
</IIIFPlayer>
```
<img width="591" alt="Screenshot 2024-11-18 at 2 22 51 PM" src="https://github.com/user-attachments/assets/ff0d9599-21ab-4647-845b-d0512d9fca97">

Adds a button to the top of the component to enable collapse/expand multiple sections at the same time when there are multiple collapsible structures available.

---

### Table of Contents

Most of IIIF Manifest producers at the moment don't create content for `structures` property for their Manifests. This leads ealier versions (`@samvera/ramp@v5.2.0` or below) of Ramp to display `'There are no structures in the Manifest'` message in the `StructuredNavigation` component for these Manifests. And, the only mechanism to move between Canvases for such Manifests is using the previous/next buttons in the player.

For the `@samvera/ramp` versions after `5.2.0`, `StructuredNavigation` builds a default table of contents from the Manifest's `items` list (Canvases) when there are no `structures` to display. This is similar to the index other IIIF clients (e.g. Mirador and Universal viewer) build for these Manifests.

Ramp builds a table of contents when:
- the Manifest has no `structures` property, or the given `structures` has no Ranges
- every top-level Range in `structures` has a `behavior` of either `"no-nav"` or `"thumbnail-nav"`. The [IIIF Presentation 3.0 spec](https://iiif.io/api/presentation/3.0/#behavior) mentions these Ranges should not be displayed in navigation.

The generated table of contents has one section per Canvas, in the same order as the Manifest's `items` and,
- each section uses the Canvas `'label'` as its text and shows the Canvas duration
- clicking, or selecting a section via keyboard navigation, loads the Canvas in the player from its start

For playlists, a playlist item is displayed for each item using its duration for full media files and media fragment information with start and end times for clipped items.

Try this with the following Manifests:
- [IIIF Cookbook video recipe](https://ramp.avalonmediasystem.org/?iiif-content=https://iiif.io/api/cookbook/recipe/0003-mvm-video/manifest.json), which has no `structures`
- [Internet Archives Manifest](https://ramp.avalonmediasystem.org/?iiif-content=https://iiif.archive.org/iiif/electricsheep-flock-248-32500-9/manifest.json), which has top-level Ranges in `structures` with `behavior` set to `"thumbnail-nav"`

<img width="929" height="956" alt="Screenshot 2026-12-10 at 3 23 06 PM" src="https://github.com/user-attachments/assets/37e55c8e-d37e-43e1-87d2-e28c4778dd20" />

This will be available in Ramp from **`next release of @samvera/ramp`**.

---

### Ranges spanning multiple Canvases

A given Range in `structures` can point to parts of more than one Canvas according to the definition of Range. A common example of this, is a recording that starts on side A of a tape and ends on side B, where each side is on a separate Canvas. This would be presented in IIIF as follows:

```json
{
  "id": ".../range/2",
  "type": "Range",
  "items": [
    { "id": ".../canvas/1#t=550,572", "type": "Canvas" },
    { "id": ".../canvas/3#t=0,100", "type": "Canvas" }
  ]
}
```

For the `@samvera/ramp` versions after `5.2.0`, Ramp will display each Canvas part of the such a Range as its own entry in `StructuredNavigation` as the [IIIF Presentation 3.0 spec](https://iiif.io/api/presentation/3.0/#54-range) recommends. For the example above:
- the Range is displayed as two entries with the same label with their respective durations
- the entries share the Range's index in the display suffixed by a letter in the order they appear, e.g. `11a` and `11b`
- each entry has an icon, marking it as part of a Range that spans across multiple Canvases, and screen readers announce it as such
- clicking/selecting an entry,
  - loads the respective Canvas in to the player and sets the current time to the start time of the entry
  - higlights the entry as active 
- if an entry doesn't have a media fragment then it referes to the whole Canvas
- if an entry points to a Canvas that is not in the Manifest's `items` list then it is not displayed
- active entries get highligted as playback moves through each part of the Range

By default, when playback reaches the end of the first part, the player keeps playing the rest of the Canvas (or auto-advances to the next Canvas in `items`, if auto-advance is toggled ON).

Try this with the [cross-Canvas Range sample Manifest](https://ramp.avalonmediasystem.org/?iiif-content=https://ramp.avalonmediasystem.org/manifests/prod/cross-canvas-range.json) in the demo site.

<img width="502" height="173" alt="Screenshot 2026-12-10 at 3 40 38 PM" src="https://github.com/user-attachments/assets/6cc6ed9c-f333-4832-9ee7-be347fa1d3d9" />

This will be available in Ramp from **`next release of @samvera/ramp`**.

