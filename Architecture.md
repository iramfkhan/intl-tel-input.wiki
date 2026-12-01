# Architecture

## Repository layout

| Path | Purpose |
| --- | --- |
| `src/js/intlTelInput.js.ejs` | Main plugin source (EJS template; `<%= version %>` is injected at build). |
| `src/js/data.js` | Country data array (`allCountries`). |
| `src/js/utils.js` | Custom Google libphonenumber build (source for `build/js/utils.js`). |
| `src/js/wrapper.js.ejs` | UMD wrapper that embeds the plugin and data. |
| `src/css/intlTelInput.scss`, `sprite.scss`, `demo.scss` | Styles and flag sprite definitions. |
| `src/spec/` | Jasmine tests and helpers. |
| `grunt/` | One config file per Grunt task, loaded by `load-grunt-config`. |
| `build/` | Generated output: `js/intlTelInput.js`, minified JS, `js/utils.js`, `css/`. |
| `examples/` | Example templates, partials, scripts and generated pages in `examples/gen/`. |
| `demo.html` | Local demo page. |
| `index.js`, `bower.json`, `package.json`, `intl-tel-input.jquery.json` | Package manifests and entry point. |

## Plugin lifecycle

The plugin is a standard jQuery plugin. The constructor merges user options over `defaults` with `$.extend`, then `_init` runs these steps in order:

1. `_processCountryData`: apply `onlyCountries` / `excludeCountries`, build the dial-code map (`_processCountryCodes`) and the `preferredCountries` list.
2. `_generateMarkup`: build the wrapper, selected-flag button and country list. The list is assembled as a string and added to the DOM in one go for speed.
3. `_setInitialState`: set the flag and value from the existing number, `initialCountry`, or the first country.
4. `_initListeners`: input key/focus/blur/cut/paste handlers and dropdown click handlers (`_initKeyListeners`, `_initFocusListeners`, `_initDropdownListeners`).
5. `_initRequests`: load the utils script on `window.load` and perform the auto country lookup (`_loadAutoCountry`).

`_init` returns two deferred objects (utils loaded, auto country resolved); the public wrapper combines them into the single deferred returned to the caller.

Mobile detection uses the user agent (and `Android` + `Mobile`) rather than screen size, since some phones report desktop resolutions.

## Country data format

Each entry in `allCountries` is a compact array to save bytes:

```
[ name, iso2, dialCode, priority?, areaCodes? ]
```

`priority` orders countries sharing a dial code (e.g. +1). `areaCodes` lets the plugin pick the right country for a shared dial code. About 242 countries and 227 distinct dial codes are supported (the test helpers assert these totals). Some territories are intentionally omitted (e.g. AQ, BV, GS, HM, PN, TF, UM); see the header of `data.js`.

## Utils script

`utils.js` is a precompiled libphonenumber build (~215KB minified). It is loaded lazily so it does not block page load. See the js-docs at the top of `src/js/utils.js` for how to recompile it.

## Minification and private names

The build renames private methods to short names (`_init` becomes `_a`, `_processCountryData` becomes `_b`, ...) via `grunt/replace.js`. When adding a private method, add a matching pattern there, or it will keep its long name in the minified build.
