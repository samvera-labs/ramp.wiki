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
