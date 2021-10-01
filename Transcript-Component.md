Renders transcript data related to the A/V content. This component is implemented in a different way than the other 2 components, so that it can be used independent of the `IIIFPlayer` component. In other words, this is not connected to the central state management system.

### Props Explained
Since this component is disconnected from the central state management system, it requires a couple of props. They are;
* `playerID`: `id` of the player used with the Transcript component. When using with `IIIFPlayer`, `playerID='iiif-media-player'`. For a different player pass the ID of that particular element.
* `transcripts`: a list of transcript data objects for each canvas. This accommodates IIIF manifests with multiple canvases. And each transcript object has the following properties.
    * `canvasId`: a number identifying the canvas. This property works as an index for the canvases in the IIIF manifest and starts from 0.
    * `items`: a list of transcript data items for the relevant Canvas. Each item has a `title` (the name of the transcript file appears on the dropdown menu), and a `url` (url of the file). The `url` prop accepts the following file types:
        * IIIF Manifest: with transcript data as a list of annotations either at Canvas level or at Manifest level. These annotations can either point to an external resource or list multiple annotations for each transcript fragment. **Note**: We know this is not the IIIF expected behavior and are fixing it. The fix will be in place before we release the new version.
        * Microsoft Word Document
        * Plain text file
        * WebVTT file

### How to use the Transcript component?

This component can be used,

1. With the IIIFPlayer;
```
import React from 'react';
import { IIIFPlayer, MediaPlayer, Transcript } from "@samvera/iiif-react-media-player";
import 'video.js/dist/video-js.css';
import "@samvera/iiif-react-media-player/dist/iiif-react-media-player.css";

const App = () => {
  // Get your manifest from somewhere
  const manifestUrl = "https://some-manifest-url-here.json";

  return (
    <IIIFPlayer manifestUrl={manifestUrl}>
      <MediaPlayer />
      <Transcript
        playerID="iiif-media-player"
        transcripts={[
          {
            canvasId: 0,
            items: [
              {
                title: 'WebVTT Transcript',
                url: 'http://example.com/sample.vtt',
              }
            ]
          }
        ]}
      />
    </IIIFPlayer>
  );
}

export default App;
```

2. With a different player;

```
import React from 'react';
import { Transcript } from "@samvera/iiif-react-media-player";
import "@samvera/iiif-react-media-player/dist/iiif-react-media-player.css";

const App = () => {
  return (
    <Transcript playerID={playerID} transcripts={[
      {
        canvasId: 0,
        items: [
          {
            title: 'Title',
            url: 'http://example.com/transcript.json'
          }
        ]
      }
    ]}/>
  );
}
export default App;
```

#### **NOTE**:
When using with an external player, the player element should have,
* an `id` attribute
* a `dataset` attribute, called `data-canvasindex` which identifies the current Canvas rendered on the player. This value needs to change when the player switches between the canvases. This is how the Transcript component keeps track of the current canvas, and renders the relevant set of transcript data.
