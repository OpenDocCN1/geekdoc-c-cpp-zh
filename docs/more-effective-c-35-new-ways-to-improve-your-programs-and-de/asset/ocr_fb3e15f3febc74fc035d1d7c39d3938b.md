The most common use of `reinterpret_cast` is to cast between function pointer types. For example, suppose you have an array of pointers to functions of a particular type:

```
typedef void (*FuncPtr)();    // a FuncPtr is a pointer
                                      // to a function taking no
                                      // args and returning void
FuncPtr funcPtrArray[10];     // funcPtrArray is an array
                                      // of 10 FuncPtrs
```

Let us suppose you wish (for some unfaithomable reason) to place a pointer to the following function into funcPtrArray:

```
int doSomething();
```

You can't do what you want without a cast, because doSomething has the wrong type for funcPtrArray. The functions in funcPtrArray return void, but doSomething returns an int:

```
funcPtrArray[0] = &doSomething;   // error! type mismatch
```

A reinterpret_cast lets you force compilers to see things your way:

```
funcPtrArray[0] =      // this compiles
    reinterpret_cast<FuncPtr>(&doSomething);
```

Casting function pointers is not portable (C++ offers no guarantee that all function pointers are represented the same way), and in some cases such casts yield incorrect results (see Item 31), so you should avoid casting function pointers unless your back's to the wall and a knife's at your throat. A sharp knife. A very sharp knife.

If your compilers lack support for the new casting forms, you can use traditional casts in place of static_cast, const_cast, and reinterpret_cast. Furthermore, you can use macros to approximate the new syntax:

```
#define static_cast(TYPE, EXPR)     ((TYPE)(EXPR))
#define const_cast(TYPE, EXPR)      ((TYPE)(EXPR))
#define reinterpret_cast(TYPE, EXPR) ((TYPE)(EXPR))
```

You'd use the approximations like this:

```
double result = static_cast(double, firstNumber)/secondNumber;
update(const_cast(SpecialWidget*, &sw));
funcPtrArray[0] = reinterpret_cast(FuncPtr, &doSomething);
```

These approximations won't be as safe as the real things, of course, but they will simplify the process of upgrading your code when your compilers support the new casts.