This component provides the ability to turn on/off auto-advance from a Canvas to the next when viewing a IIIF Manifest. It reads the `behavior` property at the Manifest-level, and then parses and stores the given values to a Boolean flag within Ramp's state management.

When behavior is not specified in the Manifest, this is set to not auto-advance as the default temporal behavior due to not specified being the same as no-auto-advance per the [IIIF Presentation 3.0 specification](https://iiif.io/api/presentation/3.0/#behavior).

---

### Props Explained

* _label (String)_: this has a default value of `'Autoplay` and is _not required_. This allows to customize the text of the label appears next to the auto advance toggle.

* _showLabel (Boolean)_: this has a default value of `true` and is _not required_. This allows to show/hide the label associated with the auto advance toggle.

---

### How to use AutoAdvanceToggle Component?
```jsx
import {
  IIIFPlayer,
  AutoAdvanceToggle
} from '@samvera/ramp';
import 'video.js/dist/video-js.css';
import '@samvera/ramp/dist/ramp.css';

<IIIFPlayer manifestUrl=manifestUrl manifest=manifest>
    <AutoAdvanceToggle />
</IIIFPlayer>
```

When auto advance is toggled on:
![Screenshot 2024-02-08 at 4 43 55 PM](https://github.com/samvera-labs/ramp/assets/1331659/98849752-2890-485c-9593-d1d68f0e3eb7)

When auto advance is toggled off:
![Screenshot 2024-02-08 at 4 44 24 PM](https://github.com/samvera-labs/ramp/assets/1331659/79b31fd8-3b46-4291-bad4-2bd2559d3112)

