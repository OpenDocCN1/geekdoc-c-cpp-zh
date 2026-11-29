# Section 12.5

# Pointer to Function

# 333

```
void f()
{

pf = &f1;
// OK

pf = &f2;
// error : bad return type

pf = &f3;
// error : bad argument type

pf("Hera"); // OK

pf(1); // error : bad argument type

int i = pf("Zeus");
// error : void assigned to int
}
```

The rules for argument passing are the same for calls directly to a function
and for calls to a function through a pointer.

You can convert a pointer to function to a different pointer-to-function type,
but you must cast the resulting pointer back to its original type or strange
things may happen: using P1 = int(*)(int*);