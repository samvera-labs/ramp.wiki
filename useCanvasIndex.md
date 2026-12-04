`useCanvasIndex` is a read-only custom React hook that returns the zero-based index of the Canvas currently loaded in Ramp. It allows a host application to react to Canvas changes in Ramp and keep its own UI/code in sync with Canvas changes, such as a "now playing" label or a URL with Canvas information. To achieve this historically, the host application would have had to rely on `data-*` attributes on the DOM elements, which is not a robust approach.

This is planned to be included in the **next `@samvera/ramp` release**.

> [!IMPORTANT]
> - The hook must be called from a component that is rendered inside `IIIFPlayer` because this hook reads Ramp's internal state that is exposed/wrapped by the `IIIFPlayer` component.
> - The returned index is **zero-based**. To show this in a human-readable position display, use `canvasIndex + 1`.
> - To retrieve the Canvas itself (e.g. the Canvas Object or the Canvas `id`/`label`), use the index returned by the hook with a copy of the Manifest in the host application's component (e.g. `manifest.items[canvasIndex]`).
> - The hook is **read-only**, therefore it doesn't provide a way to change the active Canvas in Ramp. To do this, use Ramp components.


> [!NOTE]
> This feature was contributed upstream by [Saira Akhter](https://github.com/Saira-A) at British Library, which was implemented as part of their efforts to integrate Ramp into [Universal Viewer](https://universalviewer.io/).

---

## Arguments

_None_

The `useCanvasIndex` hook doesn't accept any arguments.

---

## Return value

The `useCanvasIndex` hook returns an object with exactly one property:
* _canvasIndex (Number)_: a 0-based index for the active Canvas in the Manifest's `items` array. It is `0` until the Manifest loads, and stays `0` for single-Canvas Manifests.

---

## When does the return value `canvasIndex` change?

`canvasIndex` value updates whenever Ramp switches the active Canvas, including when:
- a user selects an item or section from another Canvas in the `StructuredNavigation` component
- a user clicks on the previous/next buttons in the `MediaPlayer` component
- the player auto-advances to the next Canvas at the end of the current Canvas
- a Manifest loads with a starting Canvas, set by either a `start` property in the Manifest or the `startCanvasId` prop in `IIIFPlayer`
that points to a different Canvas
- Ramp restores a saved playback position on a different Canvas on page load

---

## How to use the `useCanvasIndex` hook?

### In a React application

```js
import { IIIFPlayer, MediaPlayer, StructuredNavigation, useCanvasIndex } from '@samvera/ramp';

// Sample external React component using the exported React hook
const CurrentCanvas = () => {
  const { canvasIndex } = useCanvasIndex();
  return <p>Current Canvas index: {canvasIndex}</p>;
};

const App = () => (
  <IIIFPlayer manifestUrl="https://some-manifest-url-here.json">
    <MediaPlayer />
    <CurrentCanvas />
    <StructuredNavigation />
  </IIIFPlayer>
);
```

To use the active Canvas index outside the `IIIFPlayer` tree (e.g. a page header), call the hook in a component inside `IIIFPlayer` and pass the value up with a callback:

```js
import { useEffect, useState } from 'react';
import { IIIFPlayer, MediaPlayer, useCanvasIndex } from '@samvera/ramp';

const CanvasIndexReporter = ({ onChange }) => {
  const { canvasIndex } = useCanvasIndex();
  useEffect(() => { onChange(canvasIndex); }, [canvasIndex, onChange]);
  return null;
};

const App = () => {
  const [canvasIndex, setCanvasIndex] = useState(0);

  const setActiveCanvas = (value) => {
    setCanvasIndex(value);
  };

  return (
    <div>
      <h1>Now playing Canvas at index: {canvasIndex}</h1>
      <IIIFPlayer manifestUrl={manifestUrl}>
        <MediaPlayer />
        <CanvasIndexReporter onChange={setActiveCanvas} />
      </IIIFPlayer>
    </div>
  );
```
### With the standalone bundle (in a plain JS application)

The standalone bundle exposes the hook as `RampIIIF.useCanvasIndex`. The following example expects the Manifest URL to be fed as a query param in the URL with the key `iiif-content`.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="stylesheet" href="https://unpkg.com/@samvera/ramp/dist/ramp.css" />
  </head>
  <body>
    <script src="https://unpkg.com/@samvera/ramp/dist/ramp.standalone.umd.js"></script>
    <div id="root"></div>
    <script>
      // Import components, hook, and React
      const { IIIFPlayer, MediaPlayer, StructuredNavigation, useCanvasIndex, React, ReactDOM } = RampIIIF;
      // Parse Manifest URL
      const manifestUrl = new URLSearchParams(window.location.search).get('iiif-content');

      function CurrentCanvas() {
        const { canvasIndex } = useCanvasIndex();
        return React.createElement('p', null, 'Now playing item ' + (canvasIndex + 1));
      }

      if (!manifestUrl) {
        alert('No manifest URL provided. Add ?iiif-content=<url> to the page URL.');
      } else {
        let parsed;
        try {
          parsed = new URL(manifestUrl);
        } catch {
          alert('Invalid URL in iiif-content parameter.');
          parsed = null;
        }

        if (parsed) {
          const playerTree = React.createElement(
            IIIFPlayer,
            { manifestUrl },
            React.createElement(
              'div', { className: 'iiif-player-demo' },
              React.createElement(MediaPlayer),
              React.createElement(CurrentCanvas),
              React.createElement(StructuredNavigation)
            )
          );

          ReactDOM.createRoot(document.getElementById('root')).render(playerTree);
        }
      }
    </script>
  </body>
</html>
```