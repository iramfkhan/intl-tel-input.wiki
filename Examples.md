# Examples

Generated pages live in `examples/gen/`. Each is rendered from `examples/template.html.ejs` with an HTML partial (`examples/partials/`) and a script (`examples/js/`). Config is in `grunt/template.js`. Rebuild with `grunt examples`.

| Page | Demonstrates |
| --- | --- |
| `national-mode.html` | National entry with `getNumber` to convert to international. |
| `default-country-ip.html` | `initialCountry: "auto"` with an ipinfo.io `geoIpLookup`. |
| `modify-country-data.html` | `getCountryData` to localise country names. |
| `only-countries-europe.html` | `onlyCountries` limited to European countries. |
| `country-sync.html` | Syncing a separate country `<select>` with the plugin using `countrychange`. |
| `is-valid-number.html` | Validation on the `change` event with `isValidNumber`. |
| `hidden-input.html` | Submitting the full international number via a hidden input. |

## Adding an example

1. Add a partial in `examples/partials/` and a script in `examples/js/` (and optional CSS in `examples/css/`).
2. Add an entry in `grunt/template.js` with `title`, `desc`, `markup`, `code`, `script` and `stylesheet`.
3. Run `grunt examples`.
