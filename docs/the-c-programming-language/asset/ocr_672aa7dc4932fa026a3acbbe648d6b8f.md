```
`namespace Table {` 
`extern map<string,double> table;`
`}`
```

```
`namespace Error {` 
`extern int no_of_errors;`
`double error(const string& s);`
`}`
```

```
`namespace Driver {` 
`void calculate();`
`}`
```

The keyword `extern` is used for every variable declaration to ensure that multiple definitions do not occur as we #include `dc.h` in the various `.cpp` files. The corresponding definitions are found in the appropriate `.cpp` files.

I added standard-library headers as needed for the declarations in `dc.h`, but I did not add declarations (such as `using`-declarations) needed only for the convenience of an individual `.cpp` file.

Leaving out the actual code, `lexer.cpp` will look something like this:

```
`// lexer.cpp:`
```

```
`#include "dc.h"` 
`#include <cctype>`
`#include <iostream>      // redundant in dc.h`
```

```
`Lexer::Token_stream ts;`
```

```
`Lexer::Token Lexer::Token_stream::get() { /* ... */ }`
`Lexer::Token& Lexer::Token_stream::current() { /* ... */ }`
```

I used explicit qualification, `Lexer::`, for the definitions rather than simply enclosing them all in

```
`namespace Lexer { /* ... */ }`
```

That avoids the possibility of accidentally adding new members to `Lexer`. On the other hand, had I wanted to add members to `Lexer` that were not part of its interface, I would have had to reopen the namespace (§14.2.5).

Using headers in this manner ensures that every declaration in a header will at some point be included in the file containing its definition. For example, when compiling `lexer.cpp` the compiler will be presented with:

```
`namespace Lexer { // from dc.h`
`// ...`
`class Token_stream {` 
`public:` 
`Token get();` 
`// ...` 
`};`
`}`
```