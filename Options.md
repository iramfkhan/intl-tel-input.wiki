# Options

Pass options as an object: `$("#phone").intlTelInput({ ... })`. Country codes are [ISO 3166-1 alpha-2](http://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lower case.

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `allowDropdown` | Boolean | `true` | If `false`, no dropdown arrow, the flag is not clickable and is shown on the right as a state marker. |
| `autoHideDialCode` | Boolean | `true` | If the input holds only a dial code: remove it on blur, re-add on focus. Requires `nationalMode: false`. |
| `autoPlaceholder` | Boolean | `true` | Set the placeholder to an example number for the selected country. An existing `placeholder` attribute wins. Requires `utilsScript`. |
| `customPlaceholder` | Function | `null` | `function(selectedCountryPlaceholder, selectedCountryData)` returning a string; modifies the auto placeholder. |
| `dropdownContainer` | String | `""` | jQuery selector for where to append the dropdown (e.g. `"body"`). Useful inside `overflow: hidden` or scrolling parents. The dropdown closes on window scroll. |
| `excludeCountries` | Array | `undefined` | Countries to hide. |
| `formatOnInit` | Boolean | `true` | Format the input value during initialisation. |
| `geoIpLookup` | Function | `null` | `function(callback)`; must call `callback(countryCode)`, including on error. Used with `initialCountry: "auto"`. |
| `initialCountry` | String | `""` | Default country code, or `"auto"` (needs `geoIpLookup`). Blank means the first country in the list. |
| `nationalMode` | Boolean | `true` | Let users type national numbers. Use `getNumber` for the full international number. |
| `numberType` | String | `"MOBILE"` | Key of `intlTelInputUtils.numberType` (e.g. `"FIXED_LINE"`). Currently only affects the placeholder. |
| `onlyCountries` | Array | `undefined` | Show only these countries. |
| `preferredCountries` | Array | `["us", "gb"]` | Countries pinned to the top of the list. |
| `separateDialCode` | Boolean | `false` | Show the dial code next to the flag instead of in the input. Disables `nationalMode`. |
| `utilsScript` | String | `""` | Path to `utils.js` (e.g. `"build/js/utils.js"`). Fetched on `window.load`. |

## Removed options

- `autoFormat`: removed (see upstream issue #346).

## Option interactions

Enforced in the plugin constructor in `src/js/intlTelInput.js.ejs`:

- `separateDialCode: true` forces `nationalMode` off and also disables `autoHideDialCode`.
- `nationalMode: true` disables options that relate to inserting dial codes into the input.
- `autoHideDialCode` needs `nationalMode: false` to have any effect.

## Examples

```js
// Only show European countries
$("#phone").intlTelInput({ onlyCountries: ["gb", "fr", "de", "es", "it"] });

// Detect country from IP
$("#phone").intlTelInput({
  initialCountry: "auto",
  geoIpLookup: function(callback) {
    $.get("http://ipinfo.io", function() {}, "jsonp").always(function(resp) {
      callback((resp && resp.country) ? resp.country : "");
    });
  },
  utilsScript: "build/js/utils.js"
});
```

If you use the `js-cookie` plugin, the auto-detected country code is cached in a cookie.
