# Testing

Tests use Jasmine through `grunt-contrib-jasmine`, with `jasmine-jquery` and jQuery as vendor scripts.

## Run

```bash
npm install
grunt build      # builds, then runs jasmine
# or just the tests (after a build):
npm test         # grunt travis -> jasmine
```

The Jasmine runner loads `src/js/data.js`, `build/js/intlTelInput.min.js` and `build/js/utils.js`, so build the JS before running tests. The runner page is kept as `spec.html`.

## Layout

```
src/spec/
  helpers/helpers.js        shared setup (intlSetup, key codes, DOM getters)
  tests/
    core/      countrychangeEvent, dropdownShortcuts, initialValues,
               multipleInstances, usingDropdown, usingInput
    methods/   destroy, getExtension, getNumber, getNumberType,
               getSelectedCountryData, getValidationError,
               isValidNumber, setCountry, setNumber
    options/   one spec per option (allowDropdown ... utilsScript)
    static/    getCountryData, loadUtils
```

## Conventions

- `intlSetup(utilsScript)` resets the environment before each spec: desktop width, and utils present or removed.
- Tests that need the utils script must set it up explicitly, since `intlTelInputUtils` is nulled otherwise.
- `helpers.js` asserts `totalCountries = 242` and `totalDialCodes = 227`. Update these when you change `data.js`.

## CI

`.travis.yml` runs `grunt travis` on Node 0.10.
