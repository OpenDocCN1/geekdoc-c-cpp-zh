```
#ifndef FirstClass_H
#define FirstClass_H
class FirstClass {
  public:
    void putNr (int x);
    int getNr ( );
  private:
    int nr;
};
#endif
```

The conditional compile statement #ifndef asks if the term FirstClass_H has been previously defined to the compilation. If it has, the subsequent code up to the #endif statement is already included in the compile. Otherwise, it is now included and the term FirstClass_H is defined to the compile to avoid further redundant definitions of that code in the compile.

Subsequently, the full method definitions are given to the compile. These are included in a file with the name FirstClass.cpp. This file invokes the FirstClass.h file and then proceeds with the full method definitions as shown below. These methods do not require any other #include specifications, although many such methods do because they utilize cin, cout, and endl, as well as other iostream objects. In that case, the appropriate #include statement and using statements need to be included in the .cpp file.

```
#include "FirstClass.h"
void FirstClass::putNr (int x)
{ nr = x; }
int FirstClass::getNr ( ) { return nr; }
```

These methods may be compiled separately from the using program and then supplied to that program as object code. Or they may be included in a project build or make procedure that is available on the user’s system. In either case, the using program is not