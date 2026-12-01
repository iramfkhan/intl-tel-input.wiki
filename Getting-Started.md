# Getting Started

## 1. Install

Download the [latest release](https://github.com/jackocnr/intl-tel-input/releases/latest), or install with npm or Bower. The package depends on `jquery >= 1.7`.

## 2. Include the stylesheet

```html
<link rel="stylesheet" href="path/to/intlTelInput.css">
```

## 3. Point the CSS at the flag sprites

```css
.iti-flag {background-image: url("path/to/flags.png");}
```

Retina devices also need `flags@2x.png`. Copy the media query at the end of `src/css/intlTelInput.scss` and update the path there.

## 4. Add the script and initialise

```html
<input type="tel" id="phone">

<script src="//ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
<script src="path/to/intlTelInput.js"></script>
<script>
  $("#phone").intlTelInput();
</script>
```

## 5. Enable formatting and validation (recommended)

Pass `utilsScript` so the plugin can load the bundled libphonenumber build:

```js
$("#phone").intlTelInput({
  utilsScript: "build/js/utils.js"
});
```

Without it, `isValidNumber`, `getNumber`, `getNumberType`, `getValidationError`, `getExtension` and auto placeholders do not work. See [Options](Options) and [API Reference](API-Reference).

## Module loading

`src/js/wrapper.js.ejs` wraps the plugin in a UMD wrapper, so it works with AMD (`define`), CommonJS (`require("jquery")`) and plain browser globals.

## Waiting for initialisation

`.intlTelInput(...)` returns a jQuery deferred object. Use `.done(callback)` to run code after async work (utils script, IP lookup) finishes.
