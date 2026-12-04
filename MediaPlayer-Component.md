MediaPlayer component provides a player that facilitates playback of both audio and video media files in a Presentation 3.0 IIIF Manifest. It encapsulates a [VideoJS](https://videojs.com/) instance, which is an HTML5 player framework. `MediaPlayer` component fetches data from central state management system using ReactJS Context providers. Therefore this component must *always* be encapsulated by the `IIIFPlayer` component.

---

### Props Explained

`MediaPlayer` component accepts the following props;

* _enableFileDownload (Boolean)_ : this has a default value of `false` and is _not required_. Once this is set to `true` it adds an button with a menu to the player's control bar to display files listed under the `rendering` property for the displayed Canvas and enables downloading them. This is a [custom component](https://github.com/samvera-labs/ramp/wiki/Video.js-Customizations#file-downloads-menu) added to the Video.js instance in Ramp.

* _enablePIP (Boolean)_ : this has a default value of `false` and is _not required_. When this is set to `true`, it adds an icon to the player's control bar to enable Picture-In-Picture feature for the current player instance.

* _enablePlaybackRate (Boolean)_ : this has a default value of `false` and is _not required_. When this is set to `true`, it adds an icon-button to the player's control bar which provides a menu to select a different playback speed for the media. The available speed options are 0.5x, 0.75x, 1x, 1.5x, and 2x. _(supported from @samvera/ramp **3.2.0** onward)_

* _enableTitleLink (Boolean)_: this has a default value of `false` and is _not required_. When this is set to `true`, it adds a title bar to the video player which displays `Manifest Label - Active Canvas Label` with an href attribute linking to the URL in the active canvas's `id`. This is a custom VideoJS component added to the VideoJS instance in Ramp. _(supported from @samvera/ramp **3.2.0** onward)_

* _withCredentials (Boolean)_: this has a default value of `false` and is _not required_. Once this is set to `true` it causes the VideoJS component to include any available `Authentication` and `Cookie` headers with [XHR requests](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/withCredentials). There are special server-side CORS requirements that go along with this option – specifically, the streaming server should include an appropriate [`Access-Control-Allow-Credentials`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Credentials) header, and a non-wildcard [`Access-Control-Allow-Origin`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Origin) specifying the server originating the request. _(supported from @samvera/ramp **3.2.0** onward)_

* _language (String)_: this has a default value of `"en"` and is _not required_. This prop accepts a valid language code from [IANA Language Subtag registry](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry). If the given language code doesn't match with any of the existing language file with .json extension, Ramp defaults to English language. _(supported from @samvera/ramp **3.3.0** onward)_ 

* _resumeCache (Object)_: this has a default value of `{ enable: false, ttlDays: 30, maxItems: 200 }` and is _not required_. When `resumeCache.enable` is set to `true`, the player saves and restores the playback position per Manifest using the browser's `localStorage`, storing the most recently active Canvas URL and playback time for each Manifest. The `ttlDays` property sets how many days a saved position is retained before expiring, and `maxItems` limits the number of  Manifest entries stored using an LRU eviction strategy. When `resumeCache.enable` is set to `false`, any previously saved positions are cleared from storage. If the prop is initialized partially, Ramp applies default prop values to the rest of the properties. (**support from `@samvera/ramp@5.1.0`**)

* _showWaveform (Boolean)_: this has a default value of `false` and is _not required_. When this is set to `true` and the current Canvas has a waveform referenced via `seeAlso` or `accompanyingCanvas` property a toggle control is added to the player's control-bar to turn ON/OFF waveform display panel. When the toggle is ON, a panel is shown beneath the player similar to track-scrubber to display the waveform data. This panel supports displaying both image and binary waveform information. (**support from `@samvera/ramp@5.2.0`**).
---

### How to use the MediaPlayer component?

```jsx
import { IIIFPlayer, MediaPlayer } from '@samvera/ramp';
import 'video.js/dist/video-js.css';
import '@samvera/ramp/dist/ramp.css';

<IIIFPlayer manifestUrl="http://example.com/manifest.json">
  <MediaPlayer enableFileDownload={true} />
</IIIFPlayer>;
```

This code generates the MediaPlayer component with the file download icon in the player's control bar;
![Screenshot 2024-02-15 at 11 30 59 AM](https://github.com/samvera-labs/ramp/assets/1331659/cc2dce67-c2de-494c-b13b-15c0189b246e)

When `enablePIP={true}` is added to the MediaPlayer component player is created with the Picture-In-Picture menu icon in the control bar;
![Screenshot 2024-02-15 at 11 30 07 AM](https://github.com/samvera-labs/ramp/assets/1331659/9ae59926-2b27-4a25-be1f-66186b76504b)

The Video.js instance underneath the MediaPlayer component has a couple of custom Video.js components implemented in the Ramp code to add extra functionality to the player. Please read more on these custom components [here](https://github.com/samvera-labs/ramp/wiki/Video.js-Customizations).

---

### Player hotkeys

For ease of use of the media player, hotkeys (keyboard shortcuts) are enabled for player functionalities. A hotkey is a key or a key combination on a computer keyboard when pressed at one time performs a task <sup>[1]</sup> .
List of supported hotkeys in the player are as follows;
- `Space` key: play/pause media playback
- `M` key: mute/un-mute media
- `F` key: toggle full-screen on/off
- `Up arrow` key: increase volume by 10% (full volume is equal to 100%)
- `Down arrow` key: decrease volume by 10%
- `Left arrow` key: jump 5 seconds backward from the current time in the player
- `Right arrow` key: jump 5 seconds forward from the current time in the player

---

### Inaccessible resource display

When a given resource in a Canvas is not available to be played either due to permissions or it's general unavailability, it is generally indicated in the Canvas as an empty list of `Annotation` under `AnnotationPage`. 
Ramp handles this use-case by displaying a message in the player space. This message is parsed from `placeholderCanvas` property of the same Canvas if available, and if not Ramp sets it to a default message specified in the code.

![Screenshot 2024-07-18 at 10 42 28 AM](https://github.com/user-attachments/assets/1d26f2e9-cfe1-4910-b202-e23675c4140c)

And when `AutoAdvanceToggle` is turned ON, this message is accompanied with a 10 second timer which automatically loads the next Canvas in the Manifest when the time is up.

The `Previous`/`Next` buttons and the timer display was added in @samvera/ramp **3.2.0**.

---

### Forced TextTracks as subtitles/captions

> Forced subtitles/captions are common on movies and only provide subtitles when the characters speak a foreign or alien language, or a sign, flag, or other text in a scene is not translated in the localization and dubbing process. <sup>[2]</sup>

Ramp parser can identify these type of forced subtitle/caption text-tracks in the `supplementing` annotations by `[forced]` text in the Annotation's `label` property. Then auto-enable the forced caption in the player even when the user has subtitles/captions turned off.
Annotation for a forced subtitle/caption can look as follows in the Manifest,

```js static
"annotations": [
  {
    "id": "https://.../lunchroom_manners/canvas/1/page/2",
    "type": "AnnotationPage",
    "items": [
      {
        "id": "https://.../lunchroom_manners/canvas/1/annotation/webvtt",
        "type": "Annotation",
        "motivation": "supplementing",
        "body": {
          "id": "https://.../lunchroom_manners/lunchroom_manners.vtt",
          "type": "Text",
          "format": "text/vtt",
          "label": { "en": [ "WebVTT Transcript [forced]" ] }
        },
        "target": "https://.../lunchroom_manners/canvas/1"
      }
    ]
  }
]
```
Ramp uses the browser's `localStorage` to store user's preference for turning captions/subtitles ON/OFF. This is stored as a boolean flag with the key `startCaptioned`, and toggled when the user turn ON/OFF subtitles/captions in the player. Read more on saved player states [here](https://github.com/samvera-labs/ramp/wiki/Storing-Player-States).

This value is toggled only when the user interacts with the subtitles/captions menu to turn ON/OFF subtitles/captions.

When there is a forced subtitle/caption text-track in a Canvas, Ramp auto-enables the forced text track overriding the behavior specified by this flag. This auto-enabling of the forced text-track doesn't toggle the `startCaptioned` flag in the `localStorage`.

The following short-clip shows how Ramp auto-enables a forced subtitle/caption when a captions are turned off in the user's browser `localStorage`.

https://github.com/user-attachments/assets/32118949-c4a4-4736-88db-02b389e5f19e

This feature is enabled in Ramp from **`@samvera/ramp v5.0.0`** onward.

---
### Audio Description (AD) support

To enable text-to-speech for audio description text-tracks, Ramp uses the WebAPI's `speechSynthesis` feature. It is natively supported by all modern browsers.

Ramp reads and parses `supplementing` annotations and identifies the audio-description text-tracks by the `/descriptions` at the end of the Annotation id. Then, Ramp marks this text-track with `kind="descriptions"`. 
**Important**: Ramp expects only one audio-description text-track because, the AD control in the player's controls is a toggle button.

Then Ramp builds this audio-description text-track into the `<track>` elements in the player. With this, VideoJS is made aware of the audio-description track and starts treating it as a text-track by doing the necessary parsing and attaching necessary events internally.

Ramp at the same time builds a custom toggle button into the player's control-bar. This is set to be turned OFF by default (on page load). When turned ON, it displays a green border at the bottom of the button similar to captions button.
**Important**: the AD feature can be turned ON in Ramp at the same time as captions unlike in native VideoJS.

<img width="725" height="414" alt="Video player with AD feature turned on, highlighted by red square" src="https://github.com/user-attachments/assets/1e744406-e05c-4a76-8fe8-29e619773b69" />

Behavior of the AD functionality is as follows:
- When player is paused and AD is toggled `ON`:
  - cues are read aloud when the timestamp of a cue is made current via seek/scrub user actions
  - if the user toggles `OFF` the AD button during speech synthesis, speech synthesis is immediately stopped
- When player is playing and AD is toggled `ON`:
  - player is paused when the player reaches a cue in the AD track
  - then the cue is read aloud
  - if the user toggles `OFF` the AD button during speech synthesis, speech synthesis is immediately stopped
  - playback is resumed once speech synthesis ends

This feature is enabled in Ramp from **`@samvera/ramp v5.1.0`** onward.

---

### Resume playback

When the `resumeCache` prop (read more above) is enabled, the player automatically saves the current playback position as a user watches the media. If the user navigates away mid-playback and returns to the same item at a later time, the user is presented with an option to resume playback from the saved playback position.

Any information in `start` [property](https://iiif.io/api/presentation/3.0/#start) specified in the Manifest or information passed via `startCanvasId`/`startCanvasTime` props ([read more](https://github.com/samvera-labs/ramp/wiki/IIIFPlayer-Component#props-explained)) takes precedence over the saved playback information.
- when a starting Canvas is specified, Ramp checks if the saved playback position corresponds to the starting Canvas. If it is then, display resume modal. Otherwise load the starting Canvas into the player and do not display the resume modal
- when a starting time is specified, Ramp skips the resume modal entirely and respect the user specified start time

<img width="861" height="916" alt="Ramp loads the saved Canvas and display a message" src="https://github.com/user-attachments/assets/2b4d3678-01c0-4210-bb34-fda094a99080" />

The saved position expires after a configurable number of days and is cleared automatically when the media ends or restarted from the beginning.

This feature uses the browser's `localStorage` and creates an entry for each Manifest, with the information from the last played Canvas. This is saved in a bounded array with the key `playbackPositions` in `localStorage`. The array is designed as an LRU cache with a configurable max capacity. 

This feature is enabled in Ramp from **`@samvera/ramp v5.1.0`** onward.

---

### Waveform Display

When `showWaveform` is turned ON (set to `true`) in the props, the `MediaPlayer` component displays a toggle control in the player's control bar that allows a waveform panel to be shown/hidden beneath the player. Even when this is turned ON in props, Ramp checks for the availability of waveform information for the current Canvas referenced either via `seeAlso` or `accompanyingCanvas` before adding the player control.

<img width="1071" height="120" alt="Screenshot 2026-11-11 at 9 15 11 AM" src="https://github.com/user-attachments/assets/d9fd26aa-dca5-4e6b-a23a-db85e910ea9f" />

For audio players, when the current Manifest doesn't have a resume playback position (enabled via [`resumeCache`](https://github.com/samvera-labs/ramp/wiki/MediaPlayer-Component#resume-playback)), the waveform panel is shown on page load. For all other scenarios, waveform panel is collapsed on page load.

The waveform display panel supports both binary and image format waveform information. When both formats are given, binary representation takes precedence because it can provide a more granular and accurate dataset. Both data formats provide seeking the media in the waveform display where it shows the playback progress for the media.

<img width="1071" height="120" alt="Screenshot 2026-11-11 at 9 29 57 AM" src="https://github.com/user-attachments/assets/2487e9b5-3640-46b2-9db6-84bd9b1b9744" />

This feature is enabled in Ramp from **`@samvera/ramp v5.2.0`** onward.

[1]: https://www.techtarget.com/whatis/definition/hot-key
[2]: https://en.wikipedia.org/wiki/Subtitles#Categories