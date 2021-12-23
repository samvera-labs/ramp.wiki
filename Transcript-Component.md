Renders transcript data related to the A/V content. This component is implemented in a different way than the other 2 components, so that it can be used independent of the `IIIFPlayer` component. In other words, this is not connected to the central state management system.

### Props Explained
Since this component is disconnected from the central state management system, it requires a couple of props. They are;

* _playerID_: `id` of the player used with the Transcript component. When using with `IIIFPlayer`, `playerID='iiif-media-player'`. For a different player pass the ID of that particular element.

* _transcripts_: a list of transcript data objects for each canvas. This accommodates IIIF manifests with multiple canvases. And each transcript object has the following properties.
    * _canvasId_: a number identifying the canvas. This property works as an index for the canvases in the IIIF manifest and starts from 0.
    * _items_: a list of transcript data items for the relevant Canvases. Each item has a,
        * _title_: the name of the transcript file appears on the dropdown menu
        * _url_: url of the file. The `url` prop accepts the following file types:
             1.  IIIF Manifest: with transcript data presented as an annotation with `supplementing` motivation. This can be in the following formats:
                  * list of annotations for each transcript fragment
                  * annotation pointing to an external transcript, which can be one of the following file types or a `.json` file with list of annotations
             2. Microsoft Word Document
             3. Plain text file
             4. [WebVTT](https://w3c.github.io/webvtt/) file

**Note**: Both Microsoft word documents and plain text files are rendered using Google Doc Viewer in an iframe, which fails randomly. This is identified as a [known issue](https://github.com/samvera-labs/iiif-react-media-player/wiki/Known-Issues#in-transcript-component).

### How to use the Transcript component?

This component can be used,

1. With the IIIFPlayer (from this component library);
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
* an `id` attribute, which is passed into `playerID` prop in the component
* a `dataset` attribute, called `data-canvasindex` which identifies the current Canvas rendered on the player. There should be a mechanism to update this value when the player switches between the canvases. This is how the Transcript component keeps track of the current canvas, and renders the relevant set of transcript data.
