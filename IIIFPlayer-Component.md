IIIFPlayer is the main component of this component library, while the others are supporting components. All the other components needs to be wrapped by the parent IIIFPlayer component, with the exception of Transcript component (more details in the Transcript component [documentation](https://github.com/samvera-labs/ramp/wiki/Transcript-Component)).

### Props explained

The following props are accepted by the `IIIFPlayer` component, while some are _required_ and others not;
* _manifestUrl (URL)_: URL of a manifest in the wild to be fetched
* _manifest (JSON)_ : local manifest data in a JSON format
 `manifest` : accepts a JSON object representing data in a IIIF Manifest

** __Either `manifestUrl` or `manifest` is REQUIRED. If both props are given then `manifest` takes *precedence* over `manifestUrl`. At least one of the props should be provided when initializing the component__

- `customErrorMessage`: accepts a messagge to display to the user in the unlikely event of the component crashing, this has a default error message and it is _not required_. The message can include HTML markup.
- `startCanvasId`: accepts a valid Canvas ID that exists within the given Manifest, this can specify the Canvas to show in Ramp on initialization. This can be mapped to the [`start` property](https://iiif.io/api/presentation/3.0/#start) in a IIIF Manifest.
- `startCanvasTime`: accepts a valid number for a time in seconds to start playback  in the  Canvas shown in Ramp on initialization.

** __`startCanvasId` and `startCanvasTime` props takes *precedence* over the `start` property in a given IIIF Manifest. Defining either prop in the IIIFPlayer component overrides the `start` property in the IIIF Manifest.__

### How to use the IIIFPlayer component?
```
import { IIIFPlayer, MediaPlayer } from '@samvera/ramp';
import 'video.js/dist/video-js.css';
import '@samvera/ramp/dist/ramp.css';

<IIIFPlayer manifestUrl="http://example.com/manifest.json" manifest={manifest}>
  <MediaPlayer />
</IIIFPlayer>
```

The IIIFPlayer component uses Video.js a HTML5 player framework underneath it and it has a couple of custom Video.js component implementations to add some extra functionality to the player. Please read more on these custom components [here](https://github.com/samvera-labs/ramp/wiki/Video.js-Player-Interface-Customizations).