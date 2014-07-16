Higgs is an optimizing JIT compiler. Writing code that performs best on Higgs requires an understanding of the capabilities of the said compiler. Some uses of the JavaScript language are much more difficult or impossible for Higgs to effectively optimize. This page condenses advice to write better performing code.

# Objects

Objects are central to JavaScript, as such, every high-performance JIT attempts to optimize object property access. The objects in JavaScript are implemented using a system of [shapes](http://www.infoq.com/presentations/javascript-objects-spidermonkey) (also known as hidden classes). This makes reading and writing to properties much faster than if objects were implemented using dictionaries (hash maps). 

Using objects as if they were dictionaries is unfortunately very slow in Higgs. If you require a dictionary or a set, we recommend that you look into the [Map and Set classes](https://github.com/maximecb/Higgs/wiki/Libraries-Provided-by-Higgs#standard-libraries). You should also avoid deleting properties of objects if possible. Higgs implements a kind of type inference mechanism. For this reason, it may be more efficient to make it a given property always remains of the same type (e.g.: always an integer, or always a string). Floating-point properties should ideally be initialized to 0.0 (floating-point zero) instead of 0 (integer zero).

# Global Variables

# Function calls

# Strings

String concatenation is currently very slow in Higgs. Every concatenation operation will copy both strings into a concatenated string. As such, it's inefficient to build large strings by iteratively appending small strings. If you intend to concatenate many strings together, it may be preferable to add all the strings to an array, and then use the [concat method](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/concat) of the string library in conjunction with apply.