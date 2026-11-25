```
Tokenstream generated interface:
```cpp
// declarations:
export class Token { /* ... */ };
export class Token_stream { /* ... */ };
// ... definitions are implicitly made available ...
```
```

```
Tokenstream module definition:
```cpp
module Tokenstream;
// implementation support:
import std;
using namespace std;
// definitions:
export class Token { /* ... */ };
export class Token_stream { /* ... */ };
void Token_stream::putback(Token t) { /* ... */ }
void Token_stream::get() { /* ... */ }
```
```

```
calculator.cpp:
```cpp
import Tokenstream;
// uses:
// ...
Token_stream ts;
// ...
Token t = ts.get();
// ...
ts.putback(t);
// ...
```
```

Unfortunately, there is no standardized suffix for module definition (Microsoft uses .ixx, GCC .cxx, and Clang .cppm). To compile and use modules, you need to know how your specific C++ implementation handles that; cppreference.com and www.stroustrup.com/programming.html may offer some help (§0.4.1).

The generated module interface is not meant to be seen by programmers, just to be imported.

Modules offer many benefits, including fast compilation — much faster compilation than alternatives — and better isolation of concerns. That is, “implementation details” such as the use of iostream library within Tokenstream is not visible to importing code. This has important implications, such as that modules can be imported in any order:

```
import m1;
import m2;
means the same as
import m2;
import m1;
```

That is a great help to both compilers and human readers.

# 7.7.2 Header files

At the time of writing, modules are still rather new in C++. Before that, for 50 years, modularity was “simulated” through file manipulation using the notion of a header file. Given that billions of lines of code use header files and millions of programmers are familiar with them, they will be in use for many more years.