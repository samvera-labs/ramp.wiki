### What is Ramp?

Ramp stands for React Avalon Media Player, previously called as IIIF React Media Player. And it is an NPM component library written in ReactJS, which consumes a [IIIF Presentation 3.0 API](https://iiif.io/api/presentation/3.0/) Manifest to view audiovisual resources.
It is written using ReactJS, a free and open-source front-end JavaScript library for building user interfaces and UI components. One of the reasons to use ReactJS in developing this is its simplicity and flexibility, along with improvements in better performance and user experience due to its use of the Virtual DOM.
This is exported as an [NPM package](https://www.npmjs.com/package/@samvera/ramp), so that it can easily be used by applications.

### List of Components

The component library exports the following components;
1. AutoAdvanceToggle: renders `behavior` property of a given Manifest
2. IIIFPlayer: the media player created using the VideoJS HTML5 player framework
3. MarkersDisplay: renders `highlighting` annotations in a Canvas
4. MediaPlayer: renders the player with Video.js
5. MetadataDisplay: lists metadata in the IIIF Manifest
6. StructuredNavigation: renders the content structure from a IIIF Presentation 3.0 Manifest
7. SupplementalFiles: renders supplemental files with alternate representations of the resource
8. Transcript: renders transcript data related to the A/V content

