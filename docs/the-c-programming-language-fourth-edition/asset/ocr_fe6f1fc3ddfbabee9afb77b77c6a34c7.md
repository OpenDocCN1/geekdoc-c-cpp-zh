```
}
```

# Section 15.3.1

# Single-Header Organization

```
namespace Table {
extern map<string,double> table;
}
```

```
namespace Error {
extern int no_of_errors;
double error(const string& s);
}
```

```
namespace Driver {
void calculate();
}
```

The keyword extern is used for every variable declaration to ensure that multiple definitions do not occur as we #include dc.h in the various .cpp files. The corresponding definitions are found in the appropriate .cpp files.

I added standard-library headers as needed for the declarations in dc.h, but I did not add declarations (such as using-declarations) needed only for the convenience of an individual .cpp file.

Leaving out the actual code, lexer.cpp will look something like this: