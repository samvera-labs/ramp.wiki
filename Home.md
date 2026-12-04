# What is Ramp?

Ramp is a React component library for displaying audio/video resources described in either a [IIIF Presentation 3.0 API](https://iiif.io/api/presentation/3.0/) or a [IIIF Presentation 4.0 API](https://iiif.io/api/presentation/4.0/) (supported since `@samvera/ramp@5.2.0`) Manifest.

Each component handles a part of the data presented in the Manifest. Therefore, import only the components the host application needs and arrange them on the page as desired. The components are built with reusability, customizability, and accessibility in mind.

See how all the components work together in our the [demo site](https://ramp.avalonmediasystem.org/), or try each component separately in the [Storybook docs](https://samvera-labs.github.io/ramp/).

Ramp is published on NPM as [`@samvera/ramp`](https://www.npmjs.com/package/@samvera/ramp), which was previously known as the Avalon IIIF React Media Player ([`@samvera/iiif-react-media-player`](https://www.npmjs.com/package/@samvera/iiif-react-media-player)).

---

# What can Ramp do?

* **Play audio and video** with a player built using VideoJS, including captions, [audio description](https://github.com/samvera-labs/ramp/wiki/MediaPlayer-Component#audio-description-ad-support), [resume playback](https://github.com/samvera-labs/ramp/wiki/MediaPlayer-Component#resume-playback), and [waveform display](https://github.com/samvera-labs/ramp/wiki/MediaPlayer-Component#waveform-display) support in the [`MediaPlayer`](https://github.com/samvera-labs/ramp/wiki/MediaPlayer-Component) component.
* **Navigate across media resources** using the structure rendered as a clickable table of contents in the [`StructuredNavigation`](https://github.com/samvera-labs/ramp/wiki/StructuredNavigation-Component) component.
* **Display searchable transcripts** alongside the player, which enbales synchronization with playback for timed transcripts in the [`Transcript`](https://github.com/samvera-labs/ramp/wiki/Transcript-Component) component.
* **Display annotations, metadata, and supplemental files** from the Manifest in [`Annotations`](https://github.com/samvera-labs/ramp/wiki/Annotations-Component), [`MetadataDisplay`](https://github.com/samvera-labs/ramp/wiki/MetadataDisplay-Component), [`SupplementalFiles`](https://github.com/samvera-labs/ramp/wiki/SupplementalFiles-Component) components respectively.
* **Display access controlled resources** presented using [IIIF Auth 2.0](https://iiif.io/api/auth/2.0/) with [auth-flow](https://github.com/samvera-labs/ramp/wiki/IIIF-Auth-2.0-Support) implementation in the [`MediaPlayer`](https://github.com/samvera-labs/ramp/wiki/MediaPlayer-Component) component.
* **Keyboard navigation support** [for each component](https://github.com/samvera-labs/ramp/wiki/Keyboard-Accessibility) and [hotkeys support](https://github.com/samvera-labs/ramp/wiki/MediaPlayer-Component#player-hotkeys) for the player.

---

# Quick start steps in React

1. Install the library from [npmjs.com](https://www.npmjs.com/package/@samvera/ramp):

```
npm install @samvera/ramp or yarn add @samvera/ramp
```

2. Import the components into the application, use them in the code wrapped by the `IIIFPlayer` component which loads the Manifest and shares its state with the other components:

```jsx
import { IIIFPlayer, MediaPlayer, StructuredNavigation } from '@samvera/ramp';
import '@samvera/ramp/dist/ramp.css';

const App = () => (
  <IIIFPlayer manifestUrl="https://example.com/manifest.json">
    <MediaPlayer />
    <StructuredNavigation />
  </IIIFPlayer>
);
```

For information on prerequisites, supported React versions, and using Ramp without a build tool, see the [installation guide in the README](https://github.com/samvera-labs/ramp#installation-guide).

---

# Contributing
Ramp doesn't provide what you need in your application? We welcome contributions! Open a [feature request](https://github.com/samvera-labs/ramp/issues) or see the [contributing guide](https://github.com/samvera-labs/ramp/blob/main/CONTRIBUTING.md) to get started.
