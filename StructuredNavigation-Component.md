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

