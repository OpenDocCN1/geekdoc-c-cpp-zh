When not captured, there is no way to observe exactly how often a local variable is instantiated. Because the lifetimes of the instantiations are disjoint, it is possible for each instantiation to simply use the same storage location. However, when an anonymous function captures a local variable, the effects of instantiation become apparent.

The example

```
using System;

delegate void D();

class Test
{
    static D[] F() {
        D[] result = new D[3];
        for (int i = 0; i < 3; i++) {
            int x = 1 * 2 + i;
            result[i] = () => { Console.WriteLine(x); };
        }
        return result;
    }

    static void Main() {
        foreach (D d in F()) d();
    }
}
```

produces the following output:

```
1
3
5
```

However, when the declaration of x is moved outside the loop

```
static D[] F() {
    D[] result = new D[3];
    int x;
    for (int i = 0; i < 3; i++) {
        x = 1 * 2 + i;
        result[i] = () => { Console.WriteLine(x); };
    }
    return result;
}
```

the output is

```
5
5
5
```

If a for loop declares an iteration variable, that variable itself is considered to be declared outside of the loop. Thus, if the example is changed to capture the iteration variable itself,