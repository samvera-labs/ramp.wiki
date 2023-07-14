### In IIIFPlayer component
* For streaming resources, the HLS is handled by VideoJS, not in the ReactJS component. Right now only `.m3u8` files created from `.mp4` files work with VideoJS, but not those created from `.mp3` files ([related issue](https://github.com/samvera-labs/iiif-react-media-player/issues/64))

* Switching between the canvases while the media is playing logs an error into the browser console. This is because, the `VideoJS` instance in the application is trying to access the `currentTime` property while the new instance is getting created. We have tried fixing this by always checking the existence of the `VideoJS` instance in the application before accessing the properties/functions within the the `VideoJS` instance. Still, this error is shown sometimes. But this doesn't affect the functionality of the `IIIFPlayer` component. The error is as follows;
```
VIDEOJS: ERROR: TypeError: Cannot read property 'currentTime' of null at Html5.<computed> [as currentTime]
```

### In Transcript component
* WebVTT transcript files: WebVTT files can have multiple time formats in the timestamp. Right now the parser can only handle the `hh:mm:ss.tt` format. Therefore all the other time formats, the parser fails to read the transcripts, and shows the warning `Invalid transcript(s)` in the Transcript component.

### Resolved
* Google Doc Viewer randomly failing: Word documents and Plain text files are accepted as transcript files in the Transcript component. To render these file types within the component, the component uses an iframe embedding a Google Doc Viewer. Occasionally this fails; when this happens, a full reload of the page is required to restore the service. 
  
  *Solution in v1.2.1*: we have removed the Google Doc Viewer. Instead the transcript component is using [mammoth](https://www.npmjs.com/package/mammoth), an external HTML parser to convert the MS Word documents to HTML to view on page.
