Ramp is a library of React component for displaying audio/video resources from a [IIIF Presentation 3.0 API](https://iiif.io/api/presentation/3.0/) or a [IIIF Presentation 4.0 API](https://iiif.io/api/presentation/4.0/) (supported from `@samvera/ramp@5.2.0` onwards) Manifest. Each component handles one set of data related to the main IIIF resource. Import only the components the application needs and arrange them on the page in a desired layout.

To read player state from a component in the host application, use the exported [hooks](https://github.com/samvera-labs/ramp/wiki/Hooks) in Ramp.

---

### How the components fit together

`IIIFPlayer` is the wrapper for everything else, and it is _required_ to be imported and used a parent component. It loads the Manifest (from either `manifestUrl` or `manifest` props) and holds the state the other components share and use to communicate with each other. Render the other components as its children so that, they can read and update the state as needed.

The exception to this is the `Transcript` component, which can also be used on its own outside of `IIIFPlayer` component (read more in `Transcript` related [docs](https://github.com/samvera-labs/ramp/wiki/Transcript-Component)).

---

### List of components

* IIIFPlayer: loads the Manifest and provides shared state to other components. **Required wrapper**.
* Annotations: renders `TextualBody` annotations in a given Canvas
* AutoAdvanceToggle: renders `behavior` property of a given Manifest as a toggle
* MediaPlayer: renders an audio/video player with VideoJS
* MetadataDisplay: lists the Manifest/Canvas/Range metadata
* StructuredNavigation: renders the Manifest's `structures` as an interactive table of contents
* SupplementalFiles: lists supplemental files with alternate representations of the resource
* Transcript: renders transcript data related to the IIIF resource with a search function

