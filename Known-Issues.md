### In IIIFPlayer component
* When using the IIIFPlayer component, HLS is handled by VideoJS, not in the ReactJS component. Right now only `.m3u8` files created from `.mp4` files work with VideoJS, but not those created from `.mp3` files ([related issue](https://github.com/samvera-labs/iiif-react-media-player/issues/64))

### In Transcript component
* Google Doc Viewer randomly failing: Word documents and Plain text files are accepted as transcript files in the Transcript component. To render these file types within the component, the component uses an iframe embedding a Google Doc Viewer. Occasionally this fails; when this happens, a full reload of the page is required to restore the service. 