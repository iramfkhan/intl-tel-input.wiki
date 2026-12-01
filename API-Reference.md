# API Reference

## Instance methods

Call as `$("#phone").intlTelInput("methodName", args)`. Methods marked **utils** need the `utilsScript` option.

| Method | Utils | Returns | Notes |
| --- | --- | --- | --- |
| `destroy` | no | n/a | Removes the plugin from the input and unbinds all listeners. |
| `getExtension` | yes | string | e.g. `"1234"` from `"(702) 555-5555 ext. 1234"`. |
| `getNumber([format])` | yes | string | Default E.164 (`"+17024181234"`). Pass a value from `intlTelInputUtils.numberFormat` for another format. Works even in `nationalMode`. |
| `getNumberType` | yes | integer | Compare with `intlTelInputUtils.numberType`. In the US returns `FIXED_LINE_OR_MOBILE`. |
| `getSelectedCountryData` | no | object | `{ name, iso2, dialCode }` for the selected flag. |
| `getValidationError` | yes | integer | Compare with `intlTelInputUtils.validationError` (e.g. `TOO_SHORT`). |
| `isValidNumber` | yes | boolean | Expects an international number unless `nationalMode` is on. |
| `setCountry(code)` | no | n/a | Change the selected flag, e.g. `"gb"`. |
| `setNumber(number[, format])` | yes (for formatting) | n/a | Insert a number and update the flag. |

```js
if ($("#phone").intlTelInput("isValidNumber")) {
  var full = $("#phone").intlTelInput("getNumber");
} else {
  var err = $("#phone").intlTelInput("getValidationError");
  if (err == intlTelInputUtils.validationError.TOO_SHORT) { /* ... */ }
}
```

## Static methods

| Method | Description |
| --- | --- |
| `$.fn.intlTelInput.getCountryData()` | Returns the array of country objects. Modify it **before** initialising the plugin to customise the list. |
| `$.fn.intlTelInput.loadUtils(path)` | Load `utils.js` manually. Only needed when you lazy-load the plugin script itself. |

`setCountryData` was removed. Use `getCountryData` and modify the result instead.

## Events

| Event | Fired when | Handler args |
| --- | --- | --- |
| `countrychange` | The selected country changes | `(event, countryData)` |

```js
$("#phone").on("countrychange", function(e, countryData) {
  console.log(countryData.iso2);
});
```

## Globals from utils.js

`utils.js` exposes `intlTelInputUtils` with:

- `numberFormat` (E164, INTERNATIONAL, NATIONAL, RFC3966)
- `numberType` (FIXED_LINE, MOBILE, FIXED_LINE_OR_MOBILE, TOLL_FREE, ...)
- `validationError` (IS_POSSIBLE, INVALID_COUNTRY_CODE, TOO_SHORT, TOO_LONG)
