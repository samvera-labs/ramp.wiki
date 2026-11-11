Ramp adds support for parsing and playing [IIIF Presentation API 4.0](https://iiif.io/api/presentation/4.0/) Manifests alongside [IIIF Presentation API 3.0](https://iiif.io/api/presentation/3.0/) Manifests. No changes are needed in your application to use a v4.0 Manifest. Once Ramp reads a Manifest URL from the `IIIFPlayer` component's `manifestUrl` prop as usual, it detects the version and adjusts how the Manifest is read and parsed.

Presentation 4.0 support in Ramp covers both audio/video use-cases Ramp already supports for Presentation 3.0. However, it is not a complete implementation of the 4.0 specification. See [limitations](#limitations) below for what is not supported.

### Detecting the IIIF Presentation API Version

Ramp parses the version from the Manifest's `@context` property when the Manifest is loaded in `IIIFPlayer`. The detected version is then stored in Ramp's central state and used in every parsing function that reads version-specific properties.

| `@context` value | IIIF API Version used by Ramp |
| --- | --- |
| `"http://iiif.io/api/presentation/4/context.json"` | 4 |
| An array that includes `"http://iiif.io/api/presentation/4/context.json"` | 4 |
| `"http://iiif.io/api/presentation/3/context.json"`, or an array that includes it | 3 |
| Missing, or any other value | 3 |

Ramp defaults to version 3 when the `@context` is missing or not recognized. This keeps Manifests that worked with earlier releases (pre `@samvera/ramp@v5.2.0`) of Ramp working the same way.

### Supported Containers

Presentation 4.0 introduces [`Containers`](https://iiif.io/api/presentation/4.0/#containers) as a general term for the resources that hold content, with `Canvas`, `Timeline`, and `Scene` as `type` values. Ramp supports the following `Container` types:

- `Canvas` with a `duration` property: identified as video content. In Presentation 4.0 a `Canvas` can also hold only images, so Ramp _requires_ a defined `duration` property in the Container before it treats a `Canvas` as a video resource. Ramp does not support media from a `Canvas` without a `duration` (an image).
- `Timeline`: identified as audio content. A `Timeline` has a `duration` but no `width`/`height`.

In Presentation 3.0 Manifests, Ramp keeps its existing behavior and reads every `Canvas` without the `duration` check.

### Renamed Properties

IIIF Presentation API 4.0 renames descriptive properties that link a `Container` to another `Container` for providing additional content for use before the main content of the resource that has the linked `Container` is rendered. Ramp reads the property name that matches the Manifest's version:

| Purpose | Presentation 3.0 | Presentation 4.0 |
| --- | --- | --- |
| Poster image, or message for an inaccessible item | `placeholderCanvas` | `placeholderContainer` |
| Waveform in image format | `accompanyingCanvas` | `accompanyingContainer` |

Ramp does not fallback to the Presentation 3.0 property name in a Presentation 4.0 Manifest. For example, a Presentation 4.0 Manifest using `placeholderCanvas` displays no poster image, and an inaccessible item displays the default `This item cannot be played.` message instead of the label in the Manifest's `placeholderCanvas`.

### `motivation` Values

In Presentation 4.0, an Annotation's [`motivation`](https://iiif.io/api/presentation/4.0/model/#motivation) must be an array (e.g. `"motivation": ["painting"]`). In Presentation 3.0 it is conventionally a single string (e.g. `"motivation": "painting"`). Ramp accepts both formats in Manifests of either version and normalizes the value into an array, and checks whether the expected value is included in the array.

This applies to every motivation Ramp reads: `painting` for media, `supplementing` for captions, transcripts and audio description, and `highlighting`/`commenting`/`tagging` for annotations (in [Annotations component](https://github.com/samvera-labs/ramp/wiki/Annotations-Component)).

### Identifying `supplementing` Annotations with `provides`

Presentation 4.0 introduces a [`provides` property](https://iiif.io/api/presentation/4.0/model/#provides) on `supplementing` Annotations, which describes the accessibility features an Annotation offers using values from the [IIIF accessibility registry](https://iiif.io/api/registry/accessibility/). Ramp reads `provides` on `supplementing` Annotations to decide which components display each `supplementing` Annotation.

| `provides` value | Displayed in Ramp as |
| ------------- | ------------- |
| `transcript` | A transcript in the [`Transcript` component](https://github.com/samvera-labs/ramp/wiki/Transcript-Component) and a set of Annotations the [`Annotations` component](https://github.com/samvera-labs/ramp/wiki/Annotations-Component) |
| `closedCaptions` | A captions/subtitles text track in the [`MediaPlayer` component](https://github.com/samvera-labs/ramp/wiki/MediaPlayer-Component) |
| `subtitles` | A captions/subtitles text track in the `MediaPlayer` component |
| `audioDescription` | An audio description text track in the `MediaPlayer` component, and a transcript in the `Transcript` and a set of Annotations in `Annotations` components. Read more in [audio description (AD) support](https://github.com/samvera-labs/ramp/wiki/MediaPlayer-Component#audio-description-ad-support) |

An Annotation can list more than one value for the `provides` property, and Ramp displays the Annotation accordingly in different components as intended. For example, `"provides": ["transcript", "closedCaptions"]` displays the file as both a transcript and a captions track.

#### How Ramp decides when `provides` is missing

Ramp checks the `provides` property first. When `provides` is missing or empty, Ramp falls back to the convention it uses for Presentation 3.0 Manifests, and reads the last segment of the Annotation body's `id` (e.g. 'https://example.com/supplemental_files/8810/captions'):

| Last segment of the body `id` | Displayed in Ramp as |
| ------------- | ------------- |
| `transcripts` | A transcript |
| `captions` or `subtitles` | A captions/subtitles track |
| `descriptions` | An audio description track |
| Any other value | Both a transcript and a captions/subtitles track |

This fallback applies to both Presentation 3.0 and 4.0 Manifests, so Presentation 4.0 Manifests that do not use `provides` behave the same as their Presentation 3.0 equivalents.

**Note:** when `provides` lists only values Ramp does not support (e.g. `["signLanguage"]`), Ramp does not use the fallback and the respective Annotation is not displayed in any component.

### Example

The following is an example Canvas from a IIIF Presentation API 4.0 Manifest with a video, a poster image, and a WebVTT file that provides both subtitles and audio description.

```json
{
  "@context": "http://iiif.io/api/presentation/4/context.json",
  "id": "https://example.org/manifest.json",
  "type": "Manifest",
  "label": { "en": ["Lunchroom Manners"] },
  "items": [
    {
      "id": "https://example.com/canvas/1",
      "type": "Canvas",
      "height": 360,
      "width": 480,
      "duration": 572.034,
      "placeholderContainer": {
        "id": "https://example.com/canvas/1/placeholder",
        "type": "Canvas",
        "height": 728,
        "width": 962,
        "items": [
          {
            "id": "https://example.com/canvas/1/placeholder/page",
            "type": "AnnotationPage",
            "items": [
              {
                "id": "https://example.com/canvas/1/placeholder/image",
                "type": "Annotation",
                "motivation": ["painting"],
                "body": {
                  "id": "https://example.com/lunchroom_manners_poster.jpg",
                  "type": "Image",
                  "format": "image/jpeg"
                },
                "target": { "id": "https://example.com/canvas/1/placeholder", "type": "Canvas" }
              }
            ]
          }
        ]
      },
      "items": [
        {
          "id": "https://example.com/canvas/1/page",
          "type": "AnnotationPage",
          "items": [
            {
              "id": "https://example.com/canvas/1/media",
              "type": "Annotation",
              "motivation": ["painting"],
              "body": {
                "id": "https://example.com/lunchroom_manners_1024kb.mp4",
                "type": "Video",
                "format": "video/mp4",
                "height": 360,
                "width": 480,
                "duration": 572.034
              },
              "target": { "id": "https://example.com/canvas/1", "type": "Canvas" }
            }
          ]
        }
      ],
      "annotations": [
        {
          "id": "https://example.com/canvas/1/supplementing",
          "type": "AnnotationPage",
          "items": [
            {
              "id": "https://example.com/canvas/1/supplementing/1",
              "type": "Annotation",
              "motivation": ["supplementing"],
              "provides": ["audioDescription", "subtitles"],
              "body": {
                "id": "https://example.com/lunchroom_manners.vtt",
                "type": "Text",
                "format": "text/vtt",
                "label": { "en": ["Subtitles in WebVTT format"] },
                "language": ["en"]
              },
              "target": { "id": "https://example.com/canvas/1", "type": "Canvas" }
            }
          ]
        }
      ]
    }
  ]
}
```

In this example Ramp:
- detects version 4 from `@context`
- loads and plays the video in `MediaPlayer` component, because the `Canvas` has a `duration`
- displays `lunchroom_manners_poster.jpg` as the poster image from `placeholderContainer`
- adds `lunchroom_manners.vtt` as a subtitles track and an audio description track in the `MediaPlayer`, and lists it in the `Transcript` component, based on the listed `provides` values

A full sample Manifest is available in the Ramp repository at [`public/manifests/prod/lunchroom-manners-v4.json`](https://github.com/samvera-labs/ramp/blob/main/public/manifests/prod/lunchroom-manners-v4.json), and can be loaded in the [demo site](https://ramp.avalonmediasystem.org/?iiif-content=https://ramp.avalonmediasystem.org/manifests/prod/lunchroom-manners-v4.json).

### Limitations

- `Containers` with `type="Scene"` (3D content) are not supported.
- A `Canvas` without a `duration` is not played in a Presentation 4.0 Manifest, even when it holds audio or video content.
- Ramp does not fallback from a Presentation 4.0 property name to its Presentation 3.0 name, or the other way around.
- Only the `transcript`, `closedCaptions`, `subtitles`, and `audioDescription` values of `provides` are supported as of `@samvera/ramp@v5.2.0`

This is supported in Ramp from **`@samvera/ramp v5.2.0`** onward 🚀🔥.

Note: Related issues [#980](https://github.com/samvera-labs/ramp/issues/980) and [#1009](https://github.com/samvera-labs/ramp/issues/1009).