The stdlib library provides wrappers for common functions in the C stdlib.

*Importing:*

```JS
// First import the stdlib module:
var stdlib = require('lib/stdlib');
```

The following functions are provided:

```JS
// Allocate memory with malloc
var mem = stdlib.malloc(32);

// Resize/reallocate memory
mem = stdlib.realloc(64);

// Free memory
stdlib.free(mem);

// Get the value of an environmental variable
var name = stdlib.getenv("LOGNAME");

// Execute a command
stdlib.system("ls -a");

// There is also popen, which will return a file-like object
var output = stdlib.popen("ls -a", "r");
print(output.read());

// Exit with return code
stdlib.exit(0);
```
