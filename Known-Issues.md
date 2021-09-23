### In IIIFPlayer component
* When using the IIIFPlayer component, HLS is handled by VideoJS not in the ReactJS component. Right now `.m3u8` files created from only `.mp4` only works with VideoJS, but not `.mp3` files ([related issue](https://github.com/samvera-labs/iiif-react-media-player/issues/64))

### In Transcript component
* Google Doc Viewer randomly failing: Word documents and Plain text files are accepted as transcript files in the Transcript component. To render these file types within the component, it uses an iframe embedding a Google Doc Viewer. When this happens a full reload of the page is required to restore the service. 