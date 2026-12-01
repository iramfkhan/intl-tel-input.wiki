# Troubleshooting

**Submitting the full international number in `nationalMode`**
With Ajax, call `getNumber` before sending. With a normal form POST, either overwrite the input in a submit handler (the user sees the value change) or, better, copy `getNumber()` into a hidden input and read that on the server (see the `hidden-input` example).

**Full-width input**
```css
.intl-tel-input {width: 100%;}
```

**Input margin**
The CSS forces vertical input margin to `0` for alignment. Put margin on the `.intl-tel-input` container.

**Error messages break layout**
Insert error elements before the `.intl-tel-input` container, not before the `<input>`.

**Dropdown position wrong**
Initialise the plugin only after the `<input>` is in the DOM, so it can choose above/below correctly.

**No auto placeholder**
Omit the `placeholder` attribute, and set `utilsScript`.

**Validation / `getNumber` do nothing**
`utilsScript` is missing or not loaded yet. Wait for the returned deferred (`.done`), or use `loadUtils` if you lazy-load the plugin.

**Bootstrap input groups**
```css
.intl-tel-input {display: table-cell;}
```
Mobile Safari can crash on the arrow triangle inside an input group; work around it with `.intl-tel-input .iti-flag .arrow {border: none;}`.

**Flags don't show**
Override the paths for `flags.png` and `flags@2x.png` in your CSS (see [Getting Started](Getting-Started)).
