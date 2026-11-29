```
// table.cpp:
#include "dc.h"
std::map<std::string,double> Table::table;
```

The symbol table is a standard-library map.

File error.cpp becomes:

```
// error.cpp:
#include "dg.h"
// any more #includes or declarations
ptg10564057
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