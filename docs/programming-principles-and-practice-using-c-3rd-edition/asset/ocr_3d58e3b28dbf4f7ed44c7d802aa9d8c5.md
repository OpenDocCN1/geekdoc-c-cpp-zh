This will compile because every name has been declared, but it will not link (§1.4) because we have not defined (); that is, nowhere have we specified what () actually does.

TRY THIS
Compile the three examples above to see how the compiler complains. Then add a definition of () to get a running version.

A declaration that (also) fully specifies the entity declared is called a definition. For example:

```
int a = 7;
vector<double> v;
double sqrt(double d) { /* ... */ }
```

Every definition is (by definition) also a declaration, but only some declarations are also definitions. Here are some examples of declarations that are not definitions; if the entity refers to is used, each must be matched by a definition elsewhere in the code:

```
double sqrt(double); // no function body here
extern int a; // "extern plus no initializer" means "not definition"
```

When we contrast definitions and declarations, we follow convention and use declarations to mean "declarations that are not definitions" even though that's slightly sloppy terminology.

A definition specifies exactly what a name refers to. In particular, a definition of a variable sets aside memory for that variable. Consequently, you can't define something twice. For example:

```
double sqrt(double d) { /* ... */ } // definition
double sqrt(double d) { /* ... */ } // error: double definition
```

```
int a; // definition
int a; // error: double definition
```

In contrast, a declaration that isn't also a definition simply tells how you can use a name; it is just an interface and doesn't allocate memory or specify a function body. Consequently, you can declare something as often as you like as long as you do so consistently:

```
int x = 7; // definition
extern int x; // declaration
extern int x; // another declaration
```

```
double sqrt(double); // declaration
double sqrt(double d) { /* ... */ } // definition
double sqrt(double); // another declaration of sqrt
double sqrt(double); // yet another declaration
```

```
int sqrt(double); // error: inconsistent declarations of sqrt
```

Why is that last declaration an error? Because there cannot be two functions called sqrt taking an argument of type double and returning different types (int and double).

The extern keyword used in the second declaration of x simply states that this declaration of x isn't a definition. It is rarely useful. We recommend that you don't use it, but you'll see it in other people's code, especially code that uses too many global variables (see §7.3 and §7.5.2).