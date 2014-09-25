This is a list of JavaScript libraries that are included in the Higgs repository and the default Higgs installation.

# Custom Libraries

Higgs comes with "batteries included". These custom libraries are not part of the JavaScript standard, but ship with Higgs:

* [console](https://github.com/maximecb/Higgs/wiki/Console-Library) (console logging)
* [csv](https://github.com/maximecb/Higgs/wiki/CSV-Library) (Comma Separated Value spreadsheets)
* [dir](https://github.com/maximecb/Higgs/blob/master/source/lib/dir.js) (directory tree traversal)
* [draw](https://github.com/maximecb/Higgs/blob/master/source/lib/draw.js) (2D drawing)
* [ffi](https://github.com/maximecb/Higgs/wiki/FFI-Library) (Foreign Function Interface)
* [random](https://github.com/maximecb/Higgs/blob/master/source/lib/random.js) (Random numbers and actions)
* [stdio](https://github.com/maximecb/Higgs/wiki/STDIO-Library) (C stdio)
* [stdlib](https://github.com/maximecb/Higgs/wiki/STDLIB-Library) (C stdlib)
* [test](https://github.com/maximecb/Higgs/blob/master/source/lib/test.js) (unit test utilities)

To access any of these libraries, import them with the `require('lib/libname')` syntax, for example:

`io = require('lib/stdio')`

# Standard Libraries

These libraries are part of the JavaScript standard and are automatically accessible in Higgs, you do not need to import them. Loading of these libraries can be disabled by starting Higgs with the `--nostdlib` option.

* [stdlib/array](https://github.com/maximecb/Higgs/blob/master/source/stdlib/array.js) ([MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array))
* [stdlib/boolean](https://github.com/maximecb/Higgs/blob/master/source/stdlib/boolean.js) ([MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Boolean))
* [stdlib/date](https://github.com/maximecb/Higgs/blob/master/source/stdlib/date.js) ([MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date))
* [stdlib/error](https://github.com/maximecb/Higgs/blob/master/source/stdlib/error.js) ([MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error))
* [stdlib/function](https://github.com/maximecb/Higgs/blob/master/source/stdlib/function.js) ([MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function))
* [stdlib/global](https://github.com/maximecb/Higgs/blob/master/source/stdlib/global.js) ([MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects))
* [stdlib/json](https://github.com/maximecb/Higgs/blob/master/source/stdlib/json.js) ([MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON))
* [stdlib/map](https://github.com/maximecb/Higgs/blob/master/source/stdlib/map.js) ([MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map))
* [stdlib/math](https://github.com/maximecb/Higgs/blob/master/source/stdlib/math.js) ([MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math))
* [stdlib/number](https://github.com/maximecb/Higgs/blob/master/source/stdlib/number.js) ([MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number))
* [stdlib/object](https://github.com/maximecb/Higgs/blob/master/source/stdlib/object.js) ([MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object))
* [stdlib/regexp](https://github.com/maximecb/Higgs/blob/master/source/stdlib/regexp.js) ([MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Regexp))
* [stdlib/string](https://github.com/maximecb/Higgs/blob/master/source/stdlib/string.js) ([MDN documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String))

# Runtime Library

The [runtime library](https://github.com/maximecb/Higgs/blob/master/source/runtime/runtime.js) is always loaded by Higgs and cannot be disabled. It is a self-hosted implementation of core JavaScript primitives, such as arithmetic and bitwise operators. The runtime is the foundation on which the standard library is built. It is implemented in an extended JavaScript dialect using special [low-level primitives](https://github.com/maximecb/Higgs/wiki/Low-Level-Primitives) which allow direct expression of operations such as [type tag](http://en.wikipedia.org/wiki/Tagged_union) tests, pointer arithmetic and machine integer addition.