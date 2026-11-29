```
using X::j;
using X::k;
// hides global k
i++;
j++; // X::j
k++; // X::k
}
```

A locally declared name (declared either by an ordinary declaration or by a using-declaration) hides nonlocal declarations of the same name, and any illegal overloading of the name is detected at the point of declaration.

Note the ambiguity error for k++ in fl(). Global names are not given preference over names from namespaces made accessible in the global scope. This provides significant protection against accidental name clashes, and – importantly – ensures that there are no advantages to be gained from polluting the global namespace.

ptg10564057

When libraries declaring *many* names are made accessible through using-directives, it is a significant advantage that clashes of unused names are not considered errors.

# 14.4.2 Namespace Aliases

If users give their namespaces short names, the names of different namespaces will clash: namespace A {// shor t name, will clash (eventually)

```
// ...
```