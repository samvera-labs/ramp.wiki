# What is Ramp?

Ramp is a component library which consumes either a [IIIF Presentation 3.0 API](https://iiif.io/api/presentation/3.0/) or a [IIIF Presentation 4.0 API](https://iiif.io/api/presentation/4.0/) (supported since `@samvera/ramp@5.2.0`) Manifest to display audiovisual resources. It was previously known as the Avalon IIIF React Media Player.
It is written using ReactJS, a free and open-source front-end JavaScript library for building user interfaces and UI components. One of the reasons to use ReactJS in developing this is its simplicity and flexibility, along with improvements in better performance and user experience due to its use of the Virtual DOM.
Ramp is exported as an [NPM package](https://www.npmjs.com/package/@samvera/ramp).

# List of Components

The component library exports the following components:
* AutoAdvanceToggle: renders `behavior` property of a given Manifest
* IIIFPlayer: the media player created using the VideoJS HTML5 player framework
* Annotations: renders `TextualBody` annotations in a given Canvas
* MediaPlayer: renders the player with Video.js
* MetadataDisplay: lists metadata in the IIIF Manifest
* StructuredNavigation: renders the content structure from a IIIF Presentation 3.0 Manifest
* SupplementalFiles: renders supplemental files with alternate representations of the resource
* Transcript: renders transcript data related to the A/V content

