```
class Token { /* ... */ };

class Token_stream { /* ... */ };

extern Token_stream is;

}
```

ptg10564057

In addition to lexer.h, the implementation of the lexer depends on error.h and on the character-classification functions in <cctype> (§36.2):

```
// lexer.cpp:

#include "lexer.h"

#include "error.h"

#include <iostream>

// redundant: in lexer.h

#include <cctype>

Lexer::Token_stream is; // defaults to “read from cin”

Lexer::Token Lexer::Token_stream::get() { /* ... */ };

Lexer::Token& Lexer::Token_stream::current() { /* ... */ }; We could have factored out the #include directive for error.h as the Lexer’s _impl.h file. However, I considered that excessive for this tiny program.
```

# Section 15.3.2.1

# Other Calculator Modules