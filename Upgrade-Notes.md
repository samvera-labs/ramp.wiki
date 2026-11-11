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

---

# Upgrading from 4.0.x to 5.0.0

This upgrade includes breaking changes to React version requirements, the build system, and VideoJS dependency management.

### Breaking Changes💥

- **React 19 required**: This version drops support for React 17 and React 18. Both `react` and `react-dom` must be upgraded to `^19.0.0` before installing `@samvera/ramp@5.0.0`. To upgrade ReactJS in your application, please follow the instructions on the [ReactJS official upgrade guide](https://react.dev/blog/2025/04/05/react-19-upgrade-guide) ([related issue](https://github.com/samvera-labs/ramp/issues/638))

- **VideoJS is now bundled**: `video.js` is no longer a peer dependency — it is bundled directly into the library. After upgrading, remove it from your application dependencies:
  ```
  yarn remove video.js
  npm uninstall video.js
  ```

- **Build system migrated to Vite**: The library is now built using Vite in library mode (previously Rollup). This makes no difference to consumers as the bundle output filenames remain the same (`ramp.esm.js`, `ramp.cjs.js`, `ramp.umd.js`, `ramp.css`) ([related issue](https://github.com/samvera-labs/ramp/issues/837))

### New Features
- Add show more/less functionality to transcript cues ([related issue](https://github.com/samvera-labs/ramp/issues/841))
- Add fallback strategy for source selection ([related issue](https://github.com/samvera-labs/ramp/issues/872))
- Display player controls in error state ([related issue](https://github.com/samvera-labs/ramp/issues/878))
- Sort markers chronologically on load and updates ([related issue](https://github.com/samvera-labs/ramp/issues/897))
- Auto-enable forced text tracks (captions). Read more in [documentation](https://github.com/samvera-labs/ramp/wiki/MediaPlayer-Component#forced-text-tracks-as-subtitlescaptions) ([related issue](https://github.com/samvera-labs/ramp/issues/906))

### Bug Fixes
- Fix search highlights for searches with punctuation in untimed transcripts ([related issue](https://github.com/samvera-labs/ramp/issues/853))
- Disregard clicked timespan when highlighting timespans ([related issue](https://github.com/samvera-labs/ramp/issues/848))
- Set player time accurately when switching between canvases ([related issue](https://github.com/avalonmediasystem/avalon/issues/6531))
- Display inline supplementing annotations in the Transcript component ([related issue](https://github.com/samvera-labs/ramp/issues/857))
- Change language in collapse/expand button and heading in structure nav ([related issue](https://github.com/avalonmediasystem/avalon/issues/6532))
- Fix structure nav for multi-sectioned IA manifests ([related issue](https://github.com/samvera-labs/ramp/issues/818))
- Fix indefinite loading spinner in transcripts tab ([related issue](https://github.com/avalonmediasystem/avalon/issues/6608))
- Fix missing label parsing in annotations ([related issue](https://github.com/samvera-labs/ramp/issues/879))
- Fix MIME type for resources ([related issue](https://github.com/samvera-labs/ramp/issues/880))
- Fix transcript/annotation sync with playback for multi-source Canvas ([related issue](https://github.com/samvera-labs/ramp/issues/884))
- Fix caption synchronization for multi-source canvases across all browsers ([related issue](https://github.com/samvera-labs/ramp/issues/892))
- Fix close/expand behavior for cookbook ToC recipes (https://github.com/samvera-labs/ramp/pull/865)

### Improvements
- Remove deprecation warnings in build logs (https://github.com/samvera-labs/ramp/pull/866)
- Adjust the big-play-button sizing in video player ([related issue](https://github.com/samvera-labs/ramp/pull/871))
- Fix layout shift for vertical scrollbar appearance ([related issue](https://github.com/samvera-labs/ramp/issues/808))
- Change markers table to a table layout ([related issue](https://github.com/samvera-labs/ramp/pull/900))
- Test on latest node versions by @cjcolvar in https://github.com/samvera-labs/ramp/pull/909
- Replace `sanitize-html` with `dompurify` for HTML sanitization ([related issue](https://github.com/samvera-labs/ramp/pull/912))

---

# Upgrading from 5.0.0 to 5.1.0

## New Features
- ### MediaPlayer component:
  - AD support via additional text-tracks. More information in the [documentation](https://github.com/samvera-labs/ramp/wiki/MediaPlayer-Component#audio-description-ad-support)
  - Resume playback support. This feature is enabled via a new prop named `resumeCache`, which uses `localStorage` to cache incomplete playback positions for each Manifest. Read more about the [new prop](https://github.com/samvera-labs/ramp/wiki/MediaPlayer-Component#props-explained) and the [resume playback feature](https://github.com/samvera-labs/ramp/wiki/MediaPlayer-Component#resume-playback) in the documentation. 
- Adds a new standalone ESM build to the library, so that it can be used in non-React environments ([related issue](https://github.com/samvera-labs/ramp/issues/920))

## Bug Fixes
* Fix active and inactive tab playback and stalling for player for iPads in https://github.com/samvera-labs/ramp/pull/939
* Avoid text-track duplication for multi-source canvases in https://github.com/samvera-labs/ramp/pull/933
* Change popup menu direction based on player orientation in https://github.com/samvera-labs/ramp/pull/937

## Accessibility Fixes
* Make error and inaccessible message displays keyboard accessible by @Dananji https://github.com/samvera-labs/ramp/pull/929


# Upgrading from 5.1.0 to 5.2.0

This upgrade adds support for providing IIIF Authorization Flow API 2.0, parsing IIIF Presentation 4.0 Manifests, displaying waveform information, and displaying structure navigation for items that span multiple Canvases. It does not change React version requirements, and does not require any new peer dependencies to be installed in your application.

## Breaking Change 💥

- #### MetadataDisplay component:
  - The misspelled `sectionHeaading` prop is renamed to `sectionHeading`. If your application passes `sectionHeaading`, rename it to `sectionHeading` after upgrading, otherwise the heading falls back to the default value `'Section Details'` (https://github.com/samvera-labs/ramp/pull/963)

## New Features
- ### IIIF Authentication Flow API 2.0:
  - Ramp reads `AuthProbeService2` services on each Canvas' media resource(s), and displays a login overlay over the player before allowing playback
  - Once successfully logged-in, the media playback is made available and the player displays a logout option in the player control bar for audio and in a drop-down on the top-right corder for video when an `AuthLogoutService2` is available
  - Read more in the [documentation](https://github.com/samvera-labs/ramp/wiki/IIIF-Auth-2.0-Support) ([related issue](https://github.com/samvera-labs/ramp/issues/320))

- ### Parsing IIIF Presentation 4.0 Manifests:
  - Ramp parses Presentation 4.0 Manifests alongside Presentation 3.0 Manifests ([related issue](https://github.com/samvera-labs/ramp/issues/980))
  - Reads the `provides` property on `supplementing` Annotations to decide where each Annotation is displayed ([related issue](https://github.com/samvera-labs/ramp/issues/1009))
  - Values `transcript`, `closedCaptions`/`subtitles`, and `audioDescription` from the [IIIF accessibility registry](https://iiif.io/api/registry/accessibility/) are supported
  - Read more in the [documentation](https://github.com/samvera-labs/ramp/wiki/IIIF-Presentation-API-4.0-Support)

- ### MediaPlayer component:
  - Introduces a new prop called `showWaveform`, which has a default value of `false` and is _not required_
  - When set to `true`, it adds a button to the player's control bar to show/hide a waveform panel for Canvases that reference a waveform dataset via `seeAlso`
  - For multi-source Canvases, waveforms from each resource are combined into a single waveform spanning across the full Canvas
  - More information can be found in the component's [documentation](https://github.com/samvera-labs/ramp/wiki/MediaPlayer-Component#props-explained) ([related issue](https://github.com/samvera-labs/ramp/issues/998))

- ### MetadataDisplay component:
  - Introduces a new prop called `displayOnlyRangeMetadata`, which has a default value of `false` and is _not required_
  - When set to `true`, the component displays metadata for the active Range in `StructuredNavigation` instead of the Manifest metadata
  - More information can be found in the component's [documentation](https://github.com/samvera-labs/ramp/wiki/MetadataDisplay-Component) (https://github.com/samvera-labs/ramp/pull/1014)

- ### StructuredNavigation component:
  - Supports Range items that span across multiple Canvases. Each Canvas part of such a Range is displayed as a separate entry in the structure ([related issue](https://github.com/samvera-labs/ramp/issues/993))
  - Supports `hh:mm:ss` and `hh:mm:ss.ms` time formats in media fragments of structure items ([related issue](https://github.com/samvera-labs/ramp/issues/332))

## Bug Fixes
- Fix UX for invalid structure timespan items ([related issue](https://github.com/samvera-labs/ramp/issues/999))
- Fix captions overlap for multi-Canvas items ([related issue](https://github.com/samvera-labs/ramp/issues/946))
- Fix handling of unavailable source fallback logic, and restore playback state after fallback ([related issue](https://github.com/samvera-labs/ramp/issues/953))
- Fix playhead and duration updates when switching sources in multi-source Canvases (https://github.com/samvera-labs/ramp/pull/1016)
- Fix transcript content search for untimed text (https://github.com/samvera-labs/ramp/pull/1003) -> also released in **5.1.1**
- Handle HLS streaming errors in VideoJS (https://github.com/samvera-labs/ramp/pull/947, https://github.com/avalonmediasystem/avalon/issues/5001)

## Improvements
- Documentation moved from Styleguidist to Storybook ([related issue](https://github.com/samvera-labs/ramp/issues/956)). The new Storybook docs include,
  - a start guide and a code playground in CodeSandbox
  - examples for each component for their different use-cases and customization as stories
  - an interactive prop table for each story for observing how components react to prop value changes
- Node.js bump from 20 to 24 in development, and CircleCI tests on Node.js 26 (https://github.com/samvera-labs/ramp/pull/988)
- GitHub Actions workflow for the publish and release process ([related issue](https://github.com/samvera-labs/ramp/issues/1005))

## Developer notes
- Node.js version: `package.json` now declares an `engines` field requiring Node.js `^20.19 || ^22.12 || >=24`. This only affects environments that build Ramp from source (https://github.com/samvera-labs/ramp/pull/988)
