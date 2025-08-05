# Upgrading from v2.0.0 to v3.0.0

This upgrade carries a lot of new components and changes to the player and is backward compatible with `v2.0.0` while there are some new props added to the existing components to make them more customizable.

This version bump doesn't require any new dependencies to be installed. But `v3.0.0` doesn't require to install `yarn add videojs-hotkeys` as a peer dependency. This functionality is built into the Ramp code from `v3.0.0`, thus after installing `v3.0.0` run;
```
yarn remove videojs-hotkeys
```

## New components
- AutoAdvanceToggle component: [related documentation](https://github.com/samvera-labs/ramp/wiki/AutoAdvanceToggle-Component)
- MetadataDisplay component: [related documentation](https://github.com/samvera-labs/ramp/wiki/MetadataDisplay-Component)
- MarkersDisplay component: [related documentation](https://github.com/samvera-labs/ramp/wiki/MarkersDisplay-Component)
- SupplementalFiles component: [related documentation](https://github.com/samvera-labs/ramp/wiki/SupplementalFiles-Component)

## Changes to existing components
- ### IIIFPlayer component: 
  #### Props:
  - 3 new props added to it; they are `customErrorMessage`, `startCanvasId`, and `startCanvasTime`. These are explained in detail in the documentation [here](https://github.com/samvera-labs/ramp/wiki/IIIFPlayer-Component).

- ### MediaPlayer component:
  #### Props:
  - One new prop for disabling `Picture-In-Picture` in the player called `enablePIP`, this prop has a default value of `false`.

  ** **CHANGED DEFAULT BEHAVIOR:** **__This prop changes the default behavior of `v2.0.0`, which had `Picture-In-Picture` enabled by DEFAULT.__**

- ### Transcript component: 
  #### Props:
  - One new prop for providing a `manifestUrl`, which is the same Manifest url given to IIIFPlayer component. The component will parse the `supplementing` annotation for each Canvas in the Manifest and generate a transcripts list. More information is available in the [documentation](https://github.com/samvera-labs/ramp/wiki/Transcript-Component).
  #### Functionality changes:
  * Transcripts component used to always auto-scroll with playback when there are transcripts with time information. In `v3.0.0` the auto-scrolling can be turned on/off using the check box in the component. This is only available with transcripts with time information (e.g. WebVTT)
  * Indicates `machine generated` transcripts in the component. More information can be found in the [documentation](https://github.com/samvera-labs/ramp/wiki/Transcript-Component#using-with-machine-generated-transcripts).
![Screenshot 2024-02-14 at 4 41 27 PM](https://github.com/samvera-labs/ramp/assets/1331659/41e857cc-5b87-4cac-a352-f6c570af140f)

- ### StructuredNavigation component:
  #### UI changes:
  * In v3.0.0 the component has a new look and feel. In the new look it indicates each root-level Range explicitly, displays time information, and displays a `Scroll to see more` message on the bottom of the component when there are long structures. 

    Example from the IIIF Cookbook's [Table of Content for A/V Content recipe](https://iiif.io/api/cookbook/recipe/0026-toc-opera/);

    | In v2.0.0:  | In v3.0.0: |
    | ------------- | ------------- |
    | <img width="483" alt="Screenshot 2024-02-15 at 1 48 41 PM" src="https://github.com/samvera-labs/ramp/assets/1331659/4f159131-499f-4cee-9ed9-fe44cfdbf237">  | <img width="572" alt="Screenshot 2024-02-15 at 1 45 40 PM" src="https://github.com/samvera-labs/ramp/assets/1331659/cff98281-63de-48e5-8c27-d4040ba6eb91">  |

---

# Upgrading from 3.0.0 to 3.1.2

This upgrade includes the following changes to the existing components;

- ### MetadataDisplay component: 
  - Supports `Null` values for metadata fields
- ### MediaPlayer component:
  - Removed Video.js handling of any captions embedded into HLS manifests only supporting captions/subtitles via IIIF Annotations with `supplementing` motivation ([related issue](https://github.com/avalonmediasystem/avalon/issues/5695))
  - Minor bug fixes related to Canvas transitions, and styling
- ### StructuredNavigation component:
  - Minor bug fixes to improve usability
  - Removed strict filtering when marking structure items with media fragments ([related issue](https://github.com/samvera-labs/ramp/issues/458))
- ### Transcript component:
  #### **_New Feature:_**
  Added support for displaying SRT files with playback synchronization

---

# Upgrading from 3.1.2 to 3.2.0

This upgrade includes a version bump to Video.js from `7.21.3` to `8.10.0`, which was waiting on a Video.js upgrade to `@silvermine/videojs-quality-selector`, a plugin Ramp uses. To install the new Video.js version, run the relevant command based on the package manager used in your application;
```
yarn add video.js@8.10.0 OR npm install video.js@8.10.0
```

This upgrade includes the following changes to the existing components; 

- ### IIIFPlayer component:
  #### Props:
  - One new prop called `emptyManifestMessage` to provide a customized message to display when a given IIIF Manifest is empty. More information can be found under the component's [documentation](https://github.com/samvera-labs/ramp/wiki/IIIFPlayer-Component#props-explained)

- ### MediaPlayer component:
  #### Props:
  - This component has 3 new props in this version, and they are `enablePlaybackRate`, `enableTitleLink`, and `withCredentials` all of which are optional props. More information can be found under the component's [documentation](https://github.com/samvera-labs/ramp/wiki/MediaPlayer-Component#props-explained)
  #### Functionality changes:
  - For inaccessible/empty items the player now displays `previous`/`next` buttons to navigate through canvases along with a given message. More information can be found under the component's [documentation](https://github.com/samvera-labs/ramp/wiki/MediaPlayer-Component#inaccessible-resource-display)

- ### MetadataDisplay component:
  #### Functionality change:
  - Added support to display both `rights` and `requiredStatement` properties under both Manifest and Canvas. They are displayed after the respective metadata block in the same component ([related issue](https://github.com/samvera-labs/ramp/issues/331))

- ### Transcript component:
  #### **_New Feature:_** 
  A search within feature for all supported transcript file types was added to the Transcript component. More information can be found under the component's [documentation](https://github.com/samvera-labs/ramp/wiki/Transcript-Component#searching-transcripts)


---

# Upgrading from 3.2.0 to 3.3.0

This upgrade includes a version bump to `react` and `react-dom` libraries from `17.0.1` to `18.3.1`, and major code refactor to the state management portion of the code. 
None of these changes break the general functionalities and the user interface of the components.

**Important**: The component library can still be used with React 17. However, if you choose to upgrade to React 18; both `react` and `react-dom` need to be updated simultaneously to the same version.

To upgrade ReactJS in your application, please follow the instructions on the [ReactJS' official upgrade guide](https://react.dev/blog/2022/03/08/react-18-upgrade-guide#updates-to-client-rendering-apis).

This upgrade includes the following changes to the existing component(s); 

- ### StructuredNavigation component:
  #### Props:
  - This component has 2 new props in this version, and they are `showAllSectionsButton`, and `sectionsHeading` all of which are optional props. More information can be found in the component's [documentation](https://github.com/samvera-labs/ramp/wiki/StructuredNavigation-Component#props-explained-beta)
  #### Functionality and UI changes:
  - Carries a new button for each section in structures to easily collapse and expand the structural content within the section
  - A new button on top of the component to collapse and expand all collapsible structural content within structures, which can be enabled via `showAllSectionsButton` prop in the component.

---

# Upgrading from 3.3.0 to 4.0.0

### Bug fixes
- Avoid parsing Range resources with `behavior="thumbnail-nav"` (https://github.com/samvera-labs/ramp/issues/718)
- Fix control bar width on text zoom on iPad devices (https://github.com/samvera-labs/ramp/issues/723)
- Text zoom not uniform across Ramp components (https://github.com/samvera-labs/ramp/issues/724)
- Turn ON `nativeTextTracks` only for browsers in devices using native iOS player (https://github.com/samvera-labs/ramp/issues/727)
- Retain initial seek/scrub timestamp before playback in Safari browsers (https://github.com/samvera-labs/ramp/issues/728)
- Alignment issues causing visual artifacts for video player (https://github.com/samvera-labs/ramp/issues/734)
- Scroll to active structure section on playback (https://github.com/samvera-labs/ramp/issues/746)
- Display line breaks within cues in transcript component (https://github.com/samvera-labs/ramp/issues/750)
- Parse line breaks within cues in WebVTT and SRT files for transcripts (https://github.com/samvera-labs/ramp/pull/755)
- Check player is not null before player.trigger('resize') (https://github.com/samvera-labs/ramp/pull/760)
- Use showNotes prop in transcript search to filter cues (https://github.com/samvera-labs/ramp/pull/773)
- Structure links in later sections re-setting playhead on Canvas change (https://github.com/avalonmediasystem/avalon/issues/6264)

### Accessibility fixes
- Implement keyboard accessibility for;
  - `AutoAdvanceToggle` component. More information can be found in the [documentation](https://github.com/samvera-labs/ramp/wiki/Keyboard-Accessibility#autoadvancetoggle-component) ([related issue](https://github.com/samvera-labs/ramp/issues/796)).
  - `StructuredNavigation` component. More information can be found in the [documentation](https://github.com/samvera-labs/ramp/wiki/Keyboard-Accessibility#structurednavigation-component) ([related issue](https://github.com/samvera-labs/ramp/issues/766)).
    - Use `aria-*` values for announcing player updates for screen readers (https://github.com/samvera-labs/ramp/pull/780)
    - Change anchor tags used in structure links (https://github.com/samvera-labs/ramp/issues/767)
  - `Transcript` component. More information can be found in the [documentation](https://github.com/samvera-labs/ramp/wiki/Keyboard-Accessibility#transcript-component) ([related issue](https://github.com/samvera-labs/ramp/issues/765)).

### Feature changes
- #### MarkersDisplay component:
  - This component has 2 new props in this version, and they are `displayMotivations`, and `showMoreSettings` all of which are optional props. More information can be found in the component's [documentation](https://github.com/samvera-labs/ramp/wiki/Annotations-Component#props-explained)
  - Supports the display of annotations with `commenting`, `supplementing`, `tagging` motivations in addition to `highlighting` annotations. More information in the component's [documentation page](https://github.com/samvera-labs/ramp/wiki/Annotations-Component) NEW❗ 
  - **BREAKING CHANGE**💥 Renamed the component from `MarkersDisplay` to `Annotations`

---

# Upgrading from 4.0.0 to 4.0.1 -> 4.0.2

### Feature changes
- #### Transcript component:
    - 1 new prop added to turn ON/OFF display of metadata block at the top of a WEBVTT file in the component. More information can be found in the [documentation](https://github.com/samvera-labs/ramp/wiki/Transcript-Component)
## Bug Fixes
* Round time to milliseconds for accurate time calculations by @Dananji in https://github.com/samvera-labs/ramp/pull/835
* Remove timespan sorting in structured nav by @Dananji in https://github.com/samvera-labs/ramp/pull/842
* Scope and fix SVG CSS by @Dananji in https://github.com/samvera-labs/ramp/pull/843
* Change WebVTT validation to allow files with embedded metadata by @Dananji in https://github.com/samvera-labs/ramp/pull/844
* Browser determined download for files tab by @cjcolvar in https://github.com/samvera-labs/ramp/pull/849
* Remove untimed search hits and preserve inline styling for search within by @Dananji in https://github.com/samvera-labs/ramp/pull/852
* Fix shift+tab behavior in annotations and transcript components by @masaball in https://github.com/samvera-labs/ramp/pull/856

## Accessibility Fixes
* Implement sectioning elements/landmark roles for page navigation by @Dananji in https://github.com/samvera-labs/ramp/pull/827
* Fix a11y issues around structure and markers form by @Dananji in https://github.com/samvera-labs/ramp/pull/834
* Fix voiceover and a11y for cues in transcripts & annotations by @Dananji in https://github.com/samvera-labs/ramp/pull/859 -> **4.0.2**