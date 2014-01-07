***

**Whitespace**

 - Four spaces per tab. 
 - Indent/align with spaces.
 - No tab characters.
 - End files with one blank line.
 - Round braces are snug:
```js
    // Like so:

    if (foobar)
    {
    }

    foo(bar, baz);

    // Not like:

    if ( foobar )
    {
    }

    foo( bar, baz );

```

***

**Curly Braces**

 - Go on their own line:
```js
function foo()
{
    return "bar";
}

if (foobar)
{
}

while (foobar)
{
}
```

***

**Semicolons**

 - After any expression, return statement, or var statement:
```js
var a = b;
 
if (foo)
{
}

while (foo)
{
}

function baz()
{
    return 42;
}

var foo = function ()
{
    return 42;
};
```

***

**Commas**

 - Go at the end of the line:
```js
var foo = {
    bar : 'bar',
    baz : 'baz'
};
```

***

***Modules***

 - Prepended with the Higgs license header (TODO: link).
 - Enclosed in an [IIFE](http://en.wikipedia.org/wiki/Immediately-invoked_function_expression) (all files are evaluated in the same scope):
```js
(function()
{

    exports.myVar = 808;

    exports.myFun = function()
    {
    }

})();
```

***

**Other**

Please have a look at some of the Higgs source code to get a general impression of the style being used.