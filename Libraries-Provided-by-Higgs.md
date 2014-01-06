This is a list of JavaScript libraries that are included in the Higgs repository and the default Higgs installation.

# Standard Libraries

These libraries are part of the JavaScript standard and are automatically accessible in Higgs, you do not need to import them. Loading of these libraries can be disabled by starting Higgs with the `--nostdlib` option.

_TODO: link to relevant MDN pages_

* [stdlib/array](https://github.com/maximecb/Higgs/blob/master/source/stdlib/array.js) ([MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array))
* [stdlib/boolean](https://github.com/maximecb/Higgs/blob/master/source/stdlib/boolean.js) ([MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
* [stdlib/date](https://github.com/maximecb/Higgs/blob/master/source/stdlib/date.js) ([MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date))
* [stdlib/error](https://github.com/maximecb/Higgs/blob/master/source/stdlib/error.js)
* [stdlib/function](https://github.com/maximecb/Higgs/blob/master/source/stdlib/function.js)
* [stdlib/global](https://github.com/maximecb/Higgs/blob/master/source/stdlib/global.js)
* [stdlib/json](https://github.com/maximecb/Higgs/blob/master/source/stdlib/json.js)
* [stdlib/map](https://github.com/maximecb/Higgs/blob/master/source/stdlib/map.js)
* [stdlib/math](https://github.com/maximecb/Higgs/blob/master/source/stdlib/math.js)
* [stdlib/number](https://github.com/maximecb/Higgs/blob/master/source/stdlib/number.js)
* [stdlib/object](https://github.com/maximecb/Higgs/blob/master/source/stdlib/object.js)
* [stdlib/regexp](https://github.com/maximecb/Higgs/blob/master/source/stdlib/regexp.js)
* [stdlib/string](https://github.com/maximecb/Higgs/blob/master/source/stdlib/string.js)

# Custom Libraries

Higgs comes with "batteries included". These custom libraries are not part of the JavaScript standard, but ship with Higgs, and can be accessed by first importing them with the `require('libname')` syntax.

_TODO: link to source and wiki page describing each library (when available)_

* console
* csv
* ffi
* stdio
* stdlib