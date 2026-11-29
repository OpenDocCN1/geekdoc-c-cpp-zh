
```
// table.cpp:
#include "dc.h"
std::map<std::string,double> Table::table;
```

The symbol table is a standard-library map.

File error.cpp becomes:

```
// error.cpp:
#include "dc.h"
// any more #includes or declarations
int Error::no_of_errors;
double Error::error(const string& s) { /* ... */ }
```

Finally, file main.cpp will look like this:

```
// main.cpp:
#include "dc.h"
#include <sstream>
#include <iostream>
// redundant: in dc.h
void Driver::calculate() { /* ... */ }
int main(int argc, char* argv[]) { /* ... */ }
```

To be recognized as *the* main() of the program, main() must be a global function (§2.2.1, §15.4), so no namespace is used here.

## 15.3.1 Single-Header Organization

The physical structure of the system can be presented like this:

```
<sstream>
<map>
<string>
<cctype>
<iostream>
dc.h
table.cpp
parser.cpp
main.cpp
lexer.cpp
error.cpp
```

The headers on the top are all headers for standard-library facilities. For many forms of program analysis, these libraries can be ignored because they are well known and stable. For tiny programs, the structure can be simplified by moving all #include directives to the common header. Similarly, for a small program, separating out error.cpp and table.cpp from main.cpp would often be excessive.

This single-header style of physical partitioning is most useful when the program is small and its parts are not intended to be used separately.

Note that when namespaces are used, the logical structure of the program is still represented within dc.h. If namespaces are not used, the structure is obscured, although comments can be a help.

For larger programs, the single-header-file approach is unworkable in a conventional file-based development environment. A change to the common header forces recompilation of the whole program, and updates of that single header by several programmers are error-prone. Unless strong emphasis is placed on programming styles relying heavily on namespaces and classes, the logical structure deteriorates as the program grows.

## 15.3.2 Multiple-Header Organization

An alternative physical organization lets each logical module have its own header defining the facilities it provides. Each .cpp file then has a corresponding .h file specifying what it provides (its interface). Each .cpp file includes its own .h file and usually also other .h files that specify what it needs from other modules in order to implement the services advertised in the interface. This physical organization corresponds to the logical organization of a module. The interface for users is put into its .h file, the interface for implementers is put into a file suffixed _impl.h, and the module's definitions of functions, variables, etc., are placed in .cpp files. In this way, the parser is represented by three files. The parser's user interface is provided by parser.h:

```
// parser.h:

namespace Parser {
// interface for users

double expr(bool get);
}
```

The shared environment for the functions expr(), prim(), and term(), implementing the parser is presented by parser_impl.h:

```
// parser_impl.h:

#include "parser.h"
#include "error.h"
#include "lexer.h"

using Error::error;
using namespace Lexer;

namespace Parser {
// interface for implementers

double prim(bool get);
double term(bool get);
double expr(bool get);
}
```

The distinction between the user interface and the interface for implementers would be even clearer had we used a Parser_impl namespace (§14.3.3).

The user's interface in header parser.h is #included to give the compiler a chance to check consistency (§15.3.1).

The functions implementing the parser are stored in parser.cpp together with #include directives for the headers that the Parser functions need:

```
// parser.cpp:
#include "parser_impl.h"
#include "table.h"
using Table::table;
double Parser::prim(bool get) { /* ... */ }
double Parser::term(bool get) { /* ... */ }
double Parser::expr(bool get) { /* ... */ }
```

Graphically, the parser and the driver's use of it look like this:

- parser.h
- lexer.h
- error.h
- table.h
- parser_impl.h
- main.cpp
- parser.cpp

As intended, this is a rather close match to the logical structure described in §14.3.1. To simplify this structure, we could have #included table.h in parser_impl.h rather than in parser.cpp. However, table.h is an example of something that is not necessary to express the shared context of the parser functions; it is needed only by their implementation. In fact, it is used by just one function, prim(), so if we were really keen on minimizing dependencies we could place prim() in its own .cpp file and `#include table.h` there only:

- parser.h
- lexer.h
- error.h
- table.h
- parser_impl.h
- parser.cpp
- prim.cpp

Such elaboration is not appropriate except for larger modules. For realistically sized modules, it is common to #include extra files where needed for individual functions. Furthermore, it is not uncommon to have more than one _impl.h, since different subsets of the module's functions need different shared contexts.

Please note that the _impl.h notation is not a standard or even a common convention; it is simply the way I like to name things.

Why bother with this more complicated scheme of multiple header files? It clearly requires far less thought simply to throw every declaration into a single header, as was done for dc.h.

The multiple-header organization scales to modules several magnitudes larger than our toy parser and to programs several magnitudes larger than our calculator. The fundamental reason for using this type of organization is that it provides a better localization of concerns. When analyzing and modifying a large program, it is essential for a programmer to focus on a relatively small chunk of code. The multiple-header organization makes it easy to determine exactly what the parser code depends on and to ignore the rest of the program. The single-header approach forces us to look at every declaration used by any module and decide if it is relevant. The simple fact is that maintenance of code is invariably done with incomplete information and from a local perspective. The multiple-header organization allows us to work successfully “from the inside out” with only a local perspective. The single-header approach – like every other organization centered around a global repository of information – requires a top-down approach and will forever leave us wondering exactly what depends on what.

The better localization leads to less information needed to compile a module, and thus to faster compiles. The effect can be dramatic. I have seen compile times drop by a factor of 1000 as the result of a simple dependency analysis leading to a better use of headers.

### 15.3.2.1 Other Calculator Modules

The remaining calculator modules can be organized similarly to the parser. However, those modules are so small that they don’t require their own _impl.h files. Such files are needed only where the implementation of a logical module consists of many functions that need a shared context (in addition to what is provided to users).

The error handler provides its interface in error.h:

```
// error.h:
#include <string>
namespace Error {
int Error::number_of_errors;
double Error::error(const std::string&);
}
```

The implementation is found in error.cpp:

```
// error.cpp:
#include "error.h"
int Error::number_of_errors;
double Error::error(const std::string&) { /* ... */ }
```

The lexer provides a rather large and messy interface:

```
// lexer.h:
#include <string>
#include <iostream>
namespace Lexer {
enum class Kind : char {/* ... */};

class Token { /* ... */ };

class Token_stream { /* ... */ };

extern Token_stream is;

}
```

In addition to lexer.h, the implementation of the lexer depends on error.h and on the character-classification functions in <cctype> (§36.2):

```
// lexer.cpp:

#include "lexer.h"

#include "error.h"

#include <iostream>

// redundant: in lexer.h

#include <cctype>

Lexer::Token_stream is; // defaults to “read from cin”

Lexer::Token Lexer::Token_stream::get() { /* ... */ }

Lexer::Token& Lexer::Token_stream::current() { /* ... */ }
```

We could have factored out the #include directive for error.h as the Lexer’s _impl.h file. However, I considered that excessive for this tiny program.
