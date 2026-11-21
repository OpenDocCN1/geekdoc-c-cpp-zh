(i<=n), immediately false, so sigsum returns to its caller. This is how the activation records look:

![](bbox=[0.325, 0.193, 0.645, 0.385])

The function g returns the value 0, instead of the sum of the numbers 1 through 10.

# 18.7 By Macro Expansion

And now for something completely different—macro expansion. Here is an example of a definition of a macro for the C language:

```
#define MIN(X,Y) ( (X) < (Y) ? (X) : (Y) )
```

Here is a corresponding use of the macro:

```
a = MIN(b,c) ;
```

Although macros look like methods, and sometimes seem to work like methods, they are not macros. Before a program is run—before it is even compiled—a preprocessing step replaces each use of the macro with a complete copy of the macro body, with the actual parameters substituted for the formal parameters. In the example, the statement that uses the macro will be turned into this one:

```
a = ( (b) < (c) ? (b) : (c) )
```

The C compiler will see only the transformed version of the statement. It will never see the macro definition itself or any use of the macro. For C, and other languages with this kind of preprocessing step, another binding time should perhaps be added to the list from Chapter 4: macro-expansion time, coming right before compile time.

Macro expansion is an even older technique than by-reference parameter passing, since it was implemented in assembly-language systems long before