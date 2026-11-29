As usual, we #include the interface offered by the module – in this case, lexer.h – in the module’s implementation to give the compiler a chance to check consistency.

The symbol table is essentially self-contained, although the standard-library header <map> could drag in all kinds of interesting stuff to implement an efficient map template class:

```
// table.h:
#include <map>
#include <string>
namespace Table {
extern std::map<std::string,double> table;
}
```

Because we assume that every header may be #included in sev eral .cpp files, we must separate the declaration of table from its definition:

```
// table.cpp:
#include "table.h"
std::map<std::string,double> Table::table;
```

I just stuck the driver into main.cpp:

```
// main.cpp:
#include "parser.h"
#include "lexer.h" // to be able to set ts
#include "error.h"
```