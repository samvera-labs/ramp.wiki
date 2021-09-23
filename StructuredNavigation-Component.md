When there is structure present in the IIIF manifest, the relevant data is fed to the `StructuredNavigation` component via the central state management system. Therefore this component must always be wrapped by `IIIFPlayer`.

### How to use the component?

Using with the IIIFPlayer:
```
import { StructuredNavigation } from 'iiif-react-media-player';

<IIIFPlayer manifestUrl=manifestUrl manifest=manifest>
    <MediaPlayer />
    <StructuredNavigation />
</IIIFPlayer>
```

There are no `props` required by the `StructuredNavigation` component, because all the relevant data is fed through the central state management system.