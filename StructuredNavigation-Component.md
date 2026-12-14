When there is structural properties (`structures`) present in the IIIF manifest, the relevant data is fed to the `StructuredNavigation` component via the central state management system. Therefore this component must always be wrapped by `IIIFPlayer`.
The following props were added to the component in `@samvera/ramp@v3.3.0` to add customization to the display of the `structures`.

---

### Props Explained

`StructuredNavigation` component accepts the following props to customize the UI when displaying collapsible structures;
- _showAllSectionsButton (Boolean)_: this has a default value of `false` and is _not required_. This allows to display the collapse/expand all sections button above the structure for manifests with collapsible structures. If the given Manifest doesn't have collapsible structures, this button will not be displayed event if it's turned on via this prop. _(supported from @samvera/ramp **3.3.0** onward)_
- _sectionsHeading (String)_: this has a default value of `Sections` and is _not required_. This allows to customize the text that is shown next to collapse/expand all sections button at the top of collapsible structures. This heading is only displayed when `showAllSectionsButton=true`. _(supported from @samvera/ramp **3.3.0** onward)_
- _structurePlayback (Boolean|Object)_: this has a default value of `false` and is _not required_. This prop allows to enable/disable structure driven playback feature. It can be turned ON using Boolean shorthand to be enabled in the background as well as with a UI component using the Object format (read more [below](#structure-only-playback). For both of these cases, Ramp displays a notice for structure-only playback when the loaded media has a first timespan starting from non-zero timestamp for a11y compliance. _(from @samvera/ramp **next release** )_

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

Related issue [#1029](https://github.com/samvera-labs/ramp/issues/1029).
This will be available in Ramp from **`next release of @samvera/ramp`** 🚀.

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

Related issue [#993](https://github.com/samvera-labs/ramp/issues/993).
This will be available in Ramp from **`next release of @samvera/ramp`** 🚀.

---

### Structure-only playback

The `structures` in a IIIF Manifest can often provide a flow of playback that covers parts of the referencing media. For an example, a recording of a stage performance might have Ranges for each act, but not for the applause and breaks in-between acts. Structure-only playback lets the user play only parts described in `structures`.

This feature can be enabled via `structurePlayback` prop in the component, which is not enabled by default ([read above](https://github.com/samvera-labs/ramp/wiki/StructuredNavigation-Component#props-explained)). When enabled with appropriate prop format (Object format), a keybaord accessible toggle is displayed on top of the `StructuredNavigation` component.

When structure-only playback is toggled ON, the player:
- plays the timespans in the order they are listed in `structures`, not in time order. Reason: the Ranges in `structures` are listed in the playback order intended by the author of the Manifest.
- skips the gaps between timespans in the same Canvas.
- loads the referenced Canvas when the next timespan is in a different Canvas (e.g. the [Ranges spanning multiple Canvases](#ranges-spanning-multiple-canvases) above), and starts playback at that timespan's start time.
- pauses after the last timespan in `structures` is finished playing.

When structure-only playback is toggled OFF, the player follows the default order of Canvases in the Manifest `items` and plays each Canvas from start to end.

#### How to enable it?

The feature can be enabled using the `structurePlayback` prop as follows for different use-cases;

```jsx
// Display toggle in the UI, and toggled ON when the page loads
<StructuredNavigation structurePlayback={{ toggleOn: true, label: 'Play structure only' }} />

// Display toggle in the UI, toggled ON/OFF based on the Manifest's behavior ("auto-advance" -> ON)
<StructuredNavigation structurePlayback={{ label: 'Play structure only' }} />

// In the background, thus no toggle in the UI and always toggled ON
<StructuredNavigation structurePlayback />
```

Even when the feature is enabled, the toggle is not displayed if,
- a playlist Manifest is loaded.
- `structures` has no timespans to play, e.g. component displays the default [table of contents](#table-of-contents).

When structure-only playback is enabled and toggled ON and the first timespan in the Canvas starts with a non-zero time, Ramp displays a notice above the structure. The notice is announced to screen readers, and is dismissed once playback starts.

<img width="913" height="504" alt="Screenshot 2026-12-14 at 11 21 52 AM" src="https://github.com/user-attachments/assets/7391fb20-5c77-4b75-80d6-14de7dc98cf7" />

The notice has two buttons:
- **Got it**: which dismisses the notice. Playback starts at the first timespan when the user plays the media.
- **Turn off**: toggles structure-only playback OFF. Playback starts at `0` as usual.

When the `structurePlayback` Boolean shorthand is used to enable the feature in the background (no toggle UI), the notice is displayed without the buttons. It lets the user know why playback doesn't start at the beginning of the media.

<img width="929" height="414" alt="Screenshot 2026-12-14 at 11 22 46 AM" src="https://github.com/user-attachments/assets/802091b0-cec0-4aa6-aa81-196d83821445" />


When this feature is enabled, some user actions taken prior to starting playback can change the behavior as follows,

| User action | Where playback starts |
| --- | --- |
| Plays the media (no changes) | At the start of the first timespan in the current Canvas |
| Clicks a structure item before playing | At the clicked item. The notice is dismissed and Ramp doesn't jump to the first timespan. |
| Has a saved playback position and picks **resume** in the [resume playback](https://github.com/samvera-labs/ramp/wiki/MediaPlayer-Component#resume-playback) prompt | At the saved position. The notice is not displayed. If the saved position is in a gap between timespans, the player plays until it reaches the next timespan, and structure-only playback continues from there. |
| Seeks using the player's progress bar | At the selected time. The user's choice takes priority over structure-only playback. |

Related issue [#1010](https://github.com/samvera-labs/ramp/issues/1010).
This will be available in Ramp from **`next release of @samvera/ramp`** 🚀.

