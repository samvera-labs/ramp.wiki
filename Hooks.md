Ramp exports custom React hook(s) that let components in a host application to read Ramp's internal state, so parts of the host application that rely on Ramp's state can stay in sync with what is displayed in Ramp components on the page. For an example, a "now playing" label can update when the player moves to the next Canvas.

Hooks complement the exported [components](https://github.com/samvera-labs/ramp/wiki/Components): the components render the main IIIF resource in the player and its related information using other components, and hooks let external code react to component re-renders.

At the moment Ramp only has a single hook that is exported.

---

### Using Ramp hook(s)

* **Call the hook inside `IIIFPlayer`.** Hooks read Ramp's internal state that [IIIFPlayer](https://github.com/samvera-labs/ramp/wiki/IIIFPlayer-Component) provides, so call them from a component rendered as child of `IIIFPlayer`.
* **Follow React's [rules of hooks](https://react.dev/reference/rules/rules-of-hooks).** Always call them at the top level of a functional component, and inside React functions.
* **Hooks are read-only.** Exported hooks report Ramp's internal state; they are not written in a way to change it. To change the state in Ramp, use the components. For example, use previous/next buttons in the player to change the Canvas.

---

### Exported hook(s)
* useCanvasIndex: returns the index of the Canvas currently loaded in Ramp (**Next `@samvera/ramp` release**)