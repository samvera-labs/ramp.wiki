Ramp uses a Video.js player framework underneath the ReactJS component, to provide playback of media. Video.js provides a lot of plugins to add extra functionality the player. And Video.js also allows extending the native components to create custom components to add functionality to the Video.js instance in an application.

Ramp utilizes this feature in Video.js and has a couple of custom built components to help visualize some of the extra information within the IIIFPlayer component.

### Previous/Next Buttons

These two Video.js custom components helps to switch between canvases when there are multiple canvases in the given IIIF Manifest. They are added to the player control bar only when there are multiple canvases in the Manifest.
![prvious-next-buttons](https://github.com/samvera-labs/ramp/assets/1331659/db077794-d369-40a4-8cfe-61e5062349d6)

When the player is on the first Canvas in the Manifest, the previous button will reset the time to zero.

### File Downloads Menu

This custom component shows up in the player's control bar as a menu button when there are files listed under `rendering` property providing alternate representation of the main resource(s) presented in the Manifest. When hovering over the icon the menu is displayed, and clicking on the title of the file downloads it to user's device.

![file-download](https://github.com/samvera-labs/ramp/assets/1331659/7c173d2f-bc6b-4ed7-bd52-f1c3a578d7ac)


### Track Scrubber

Another custom Video.js component that adds extra functionality is the track scrubber, indicated within the player's control bar using a magnifying glass icon.
 
![track-scrubber-icon](https://github.com/samvera-labs/ramp/assets/1331659/1d034828-400e-49cc-868a-660b7cb49867)

Once clicked on the track scrubber button, it collapses a panel below the player to visualize the current track;

![track-scrubber-collapsed](https://github.com/samvera-labs/ramp/assets/1331659/0f07da08-cd25-4d3f-a7bb-a910c2ae9496)

This helps to scrub media fragments in structures with a finer granularity, since it visualizes a smaller time fragment in a larger area than it would within the normal progress bar in the player. This is only added to the player control bar when there are [Range items](https://iiif.io/api/presentation/3.0/#54-range) within `structures` property in the given IIIF Manifest with media fragments (Canvas references).
Examples from [IIIF Cookbook recipes](https://iiif.io/api/cookbook/) illustrating how it works in 2 different scenarios;
- Shows track scrubber button when there are Range items with Canvas references in `structures`: [cookbook recipe in Ramp](https://ramp.avalonmediasystem.org/?iiif-content=https://iiif.io/api/cookbook/recipe/0065-opera-multiple-canvases/manifest.json)
- Does not show track scrubber button when there are no `structures`: [cookbook recipe in Ramp](https://ramp.avalonmediasystem.org/?iiif-content=https://iiif.io/api/cookbook/recipe/0003-mvm-video/manifest.json)