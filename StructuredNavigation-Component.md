When there is structural properties (`structures`) present in the IIIF manifest, the relevant data is fed to the `StructuredNavigation` component via the central state management system. Therefore this component must always be wrapped by `IIIFPlayer`.

### How to use the StructuredNavigation component?

Using with the IIIFPlayer:
```
import {
  IIIFPlayer,
  MediaPlayer,
  StructuredNavigation
} from '@samvera/iiif-react-media-player';import 'video.js/dist/video-js.css';
import '@samvera/iiif-react-media-player/dist/iiif-react-media-player.css';

<IIIFPlayer manifestUrl=manifestUrl manifest=manifest>
    <MediaPlayer />
    <StructuredNavigation />
</IIIFPlayer>
```

There are no `props` required by the `StructuredNavigation` component, because all the relevant data is fed through the central state management system.