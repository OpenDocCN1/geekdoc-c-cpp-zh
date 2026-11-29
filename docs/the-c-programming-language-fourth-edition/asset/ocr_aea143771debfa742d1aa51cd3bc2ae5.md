Note that the type cannot be left out of a declaration. For example:

```
const c = 7;
// error : no type
gt(int a, int b) // error : no return type
{
return (a>b) ? a : b;
}
unsigned ui;
// OK: “unsigned”means “unsigned int”
long li;
// OK: “long” means “long int”
ptg10564057
```

In this, standard C++ differs from early versions of C and C++ that allowed the first two examples by considering int to be the type when none was specified (§44.3). This “implicit int” rule was a source of subtle errors and much confusion.

Some types have names composed out of multiple keywords, such as long long and volatile int.

Some type names don’t even look much like names, such as decltype(f(x)) (the return type of a call f(x); §6.3.6.3).

The volatile specifier is described in §41.4.

The alignas() specifier is described in §6.2.9.