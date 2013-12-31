This is a list of JavaScript libraries that are included in the Higgs repository and the default Higgs installation.

# Standard Libraries

These libraries are part of the JavaScript standard and are automatically accessible in Higgs, you do not need to import them. Loading of these libraries can be disabled by starting Higgs with the `--nostdlib` option.

_TODO: link to source files in /stdlib, link to MDN page_

* [stdlib/array](https://github.com/maximecb/Higgs/blob/master/source/stdlib/array.js) ([MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array))
* stdlib/boolean ([MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
* stdlib/date
* stdlib/error
* stdlib/function
* stdlib/global
* stdlib/json
* stdlib/map
* stdlib/number
* stdlib/object
* stdlib/regexp
* stdlib/string
* stdlib/math

# Custom Libraries

Higgs comes with "batteries included". These custom libraries are not part of the JavaScript standard, but ship with Higgs, and can be accessed by first importing them with the `require('libname')` syntax.

_TODO: link to source and wiki page describing each library (when available)_

* console
* csv
* ffi
* stdio
* stdlib