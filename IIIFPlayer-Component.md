IIIFPlayer is the main component of this component library, while the others are supporting components. All the other components needs to be wrapped by the parent IIIFPlayer component, with the exception of Transcript component (more details in the Transcript component [documentation](https://github.com/samvera-labs/ramp/wiki/Transcript-Component)).

---

### Props explained

The following props are accepted by the `IIIFPlayer` component, while some are _required_ others are not;
* _manifestUrl (URL)_: URL of a manifest in the wild to be fetched
* _manifest (JSON)_ : local manifest data in a JSON format
 `manifest` : accepts a JSON object representing data in a IIIF Manifest

** __Either `manifestUrl` or `manifest` is REQUIRED. If both props are given then `manifest` takes *precedence* over `manifestUrl`. At least one of the props should be provided when initializing the component__

- `customErrorMessage`: accepts a message to display to the user in the unlikely event of the component crashing, this has a default error message and it is _not required_. The message can include HTML markup. _(supported from @samvera/ramp **3.0.0** onward)_

- `emptyManifestMessage`: accepts a message to display to the user when the given IIIF Manifest has no canvases (items) in it yet. e.g.: a playlist manifest without any items added to it yet. This has a default message and it is _not required_. The message can include HTML markup (supported from Ramp **3.2.0** onward). _(supported from @samvera/ramp **3.2.0** onward)_

- `startCanvasId`: accepts a valid Canvas ID that exists within the given Manifest, this can specify the Canvas to show in Ramp on initialization. This can be mapped to the [`start` property](https://iiif.io/api/presentation/3.0/#start) in a IIIF Manifest. _(supported from @samvera/ramp **3.0.0** onward)_

- `startCanvasTime`: accepts a valid number for a time in seconds to start playback  in the  Canvas shown in Ramp on initialization. _(supported from @samvera/ramp **3.0.0** onward)_

** __`startCanvasId` and `startCanvasTime` props takes *precedence* over the `start` property in a given IIIF Manifest. Defining either prop in the IIIFPlayer component overrides the `start` property in the IIIF Manifest.__ 

---

### How to use the IIIFPlayer component?
```jsx
import { IIIFPlayer, MediaPlayer } from '@samvera/ramp';
import 'video.js/dist/video-js.css';
import '@samvera/ramp/dist/ramp.css';

<IIIFPlayer manifestUrl="http://example.com/manifest.json">
  <MediaPlayer />
</IIIFPlayer>
```
