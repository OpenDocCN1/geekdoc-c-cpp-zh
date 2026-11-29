```
// OK: considered explicit
Date d2 = Date{15};
// OK: explicit
Date d3 = {15};
// error : = initialization does not do implicit conversions
Date d4 = 15;
// error : = initialization does not do implicit conversions
ptg10564057
```

```
void f()
{

my_fct(15); // error : argument passing does not do implicit conversions
my_fct({15}); // error : argument passing does not do implicit
conversions my_fct(Date{15}); // OK: explicit

// ...

}
```

An initialization with an = is considered a copy initialization. In principle, a copy of the initializer is placed into the initialized object. However, such a copy may be optimized away (elided), and a move operation (§3.3.2, §17.5.2) may be used if the initializer is an rvalue (§6.4.1). Leaving out the = makes the initialization explicit. Explicit initialization is known as direct initialization.

By default, declare a constructor that can be called with a single argument explicit. You need a good reason not to do so (as for complex). If you define an implicit constructor, it is best to document